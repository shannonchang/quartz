---
title: vCenter6.0_STS簽名憑證更新
tags: [coding, 資安, 憑證, vSphere, vCenter, VCSA, SSO, STS, VMCA, vmdir, LDAP, 排查]
created: 2026-12-14
updated: 2026-12-14
source: raw/vcenter-6-0-sts-signing-cert-renewal.md
---

## 摘要（TL;DR）

VCSA 6.0（內嵌 PSC、單節點）的 VMCA 根憑證用滿 10 年後到期，VMDir 憑證檔與 STS 簽名憑證也跟著過期，服務因此起不來。
- **症狀**：`vmware-cm` 啟動失敗；修好後 `vmware-vpxd` 無法初始化，STS 回報 `InvalidTimeRange`、`Signing certificate is not valid`
- **關鍵發現**：6.0 的 STS 簽名金鑰與憑證鏈**不在** `ssoserver.p12`，**也不在** tenant 項目底下，而是存在 `CN=<LDUS_GUID>,CN=Ldus,CN=ComponentManager` 容器裡
- **解法**：用目前仍有效的 VMCA 簽一張新的 `ssoserverSign`，再用 `ldapmodify` 原地替換 `TenantCredential-1` 和 `TrustedCertChain-1`，然後重啟 `vmware-stsd`

> 不要依賴版本相近的腳本或文件，要拿**憑證本身的有效期與序號**去對應它實際存放的位置。

> ⚠️ 這是在單一環境實作後的記錄，**不是官方做法**。vSphere 6.0 已結束支援。任何寫入目錄的步驟之前都要先做 VM 快照。

## 一、為什麼現成工具無效

| 做法 | 結果 |
|------|------|
| `certificate-manager` 選項 3、4 | STS 簽名憑證已過期時會回滾 |
| `fixsts.sh`、`fixcerts.py` v3.2（vCert 前身） | 假設 tenant 底下有 `TenantCredential-N`，但 6.0 沒有 |
| 替換 `vmware-sts/conf/ssoserver.{p12,crt,key}` | 這些只是副本，STS 不從這裡讀簽名憑證 |

## 二、定位憑證：用證據而非猜測

1. 只列 tenant 項目的**屬性名稱**：裡面有 `vmwSTSTenantKey`，但沒有任何憑證屬性
2. 全目錄搜尋 `(|(userCertificate=*)(vmwSTSPrivateKey=*)…)`，找到 Ldus 容器下的 `TenantCredential-1`、`TrustedCertChain-1`
3. 解出憑證，只印公開欄位：`subject=CN=ssoserverSign`，到期日與 STS 報錯的那張一致
4. 比對憑證和 `vmwSTSPrivateKey` 的 **modulus md5**（不印出金鑰）：兩者相同，確認是同一組

```
CN=<LDUS_GUID>,CN=Ldus,CN=ComponentManager,DC=vsphere,DC=local
├── cn=TenantCredential-1
│     userCertificate ×2   葉憑證 ssoserverSign + 根憑證
│     vmwSTSPrivateKey      PKCS#8 DER（未加密）
└── cn=TrustedCertificateChains
      └── cn=TrustedCertChain-1
            userCertificate ×2   同一組葉憑證 + 根憑證
```

> 這組項目掛在 Component Manager 底下，看起來像「只屬於 CM」，但其實就是 STS 的簽名憑證。**不要刪除**，要原地替換屬性。

## 三、修復流程

| 步驟 | 重點 |
|------|------|
| 0. 準備 | VM 快照；LDAP 密碼一律用 `-W` 互動輸入；`/storage/log` 若已滿要先清理；vmdird 的 LDAPS 只支援 TLS 1.0 |
| 1. 讓 vmdird 起來 | 備份 `vmdircert.pem`、`vmdirkey.pem`，換成仍有效的 Machine SSL 憑證（可用 `vecs-cli` 匯出） |
| 2. 產生新憑證 | `CN=ssoserverSign`，RSA 2048，sha256。KeyUsage 設 digitalSignature/nonRepudiation/keyEncipherment，SAN 設 `IP:<PNID_IP>`。**有效期不得超過 VMCA 根憑證**。簽發前先確認 VMCA 的根憑證與私鑰成對 |
| 3. 轉格式 | 葉憑證和根憑證轉 DER，私鑰轉 PKCS#8 DER（`-nocrypt`）。憑證、私鑰、PKCS#8 三個 modulus md5 必須相同 |
| 4. 備份 | 用 `ldapsearch` 把兩個項目匯出成 LDIF（內含舊私鑰，權限 600） |
| 5. 產生 LDIF | `changetype: modify` + `replace:`；葉憑證在前、根憑證在後。同一項目內的多個 replace 會一起生效，不會出現金鑰和憑證不同步的中間狀態 |
| 6. 寫入並讀回 | 執行 `ldapmodify` 後讀回，確認兩個項目內容一致、金鑰與憑證成對 |
| 7. 重啟服務 | `nohup service-control … &` 搭配 `tail -f`。`--start --all` 遇到一個服務失敗就會中止，剩下的服務要逐一啟動 |

**驗證**：vpxd 日誌結尾不再出現**新的** `InvalidTimeRange`（`grep -c` 也會算到舊紀錄）；用 `administrator@vsphere.local` 登入 vSphere Client，確認 ESXi 主機為已連線。

**回滾**：還原快照，或依備份的 LDIF 寫 replace 把兩個項目換回原值，再重啟 stsd。

## 四、收尾與備案

- **收尾**：移除 `TRUSTED_ROOTS` 裡的舊根憑證（等服務穩定後再做）；檢查 SMS 憑證和 4 個 solution user 的憑證；用 `shred -u` 清掉含私鑰的暫存檔；觀察幾天沒問題後再刪快照
- **備案**：暫時把 appliance 時間調回根憑證到期前（要關閉 NTP 和 VMware Tools 時間同步）；或重建一台 vCenter 再把 ESXi 主機加回去（VM 不受影響）

## ⚠️ 常見錯誤

- 以為替換 `ssoserver.p12` 就能修好 STS
- 套用為後期 6.x 寫的腳本，沒先確認目錄結構
- 刪除 CM 容器下的項目，而不是原地替換
- 新憑證有效期設得比 VMCA 根憑證還長
- 用 `-w` 在命令列帶密碼；在日誌或截圖裡露出 `vmwSTSPrivateKey`、`vmwSTSTenantKey`
- 對前景的 `service-control` 按 Ctrl+C

## 與 Wiki 其他節點的對應

| 節點 | 關聯 |
|------|------|
| [[TLS憑證排查與內部CA]] | 同一套 PKI 觀念：根 CA → 葉憑證、私鑰成對、有效期不得超過簽發者。那篇是「自建內部 CA」，這篇是「內建 CA（VMCA）到期後的連鎖失效」 |
| [[零的零次方]] | 同樣是「規則被推出適用範圍」：為 6.x 後期版本寫的腳本，套到 6.0 就失效 |
| [[飲食建議的適用邊界]] | 版本相近的文件不等於適用：先確認前提（結構、版本）再套用方法 |

## 關聯（Links）

### 相關節點
- [[TLS憑證排查與內部CA]] — 憑證／內部 CA 實務
- [[零的零次方]] — 適用邊界思維
- [[飲食建議的適用邊界]] — 情境錯位

### 上層概念
- 無（資安／基礎設施節點目前尚未有主題聚合頁）

### 下層概念
- 無
