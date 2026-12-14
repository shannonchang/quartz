---
title: TLS憑證排查與內部CA
tags: [coding, 資安, TLS, 憑證, SAN, 內部CA, IIS, XCA, PowerShell, Mixed Content, 排查]
created: 2026-11-23
updated: 2026-12-14
source: raw/iis-internal-cert-notes.md
---

## 摘要（TL;DR）

兩個實戰案例整理出的憑證排查與內部 CA 建置流程：
1. **外部網站 `www.temp.url` 報 `ERR_CERT_COMMON_NAME_INVALID`**：DNS 正確，問題是憑證 SAN 只有裸網域、少了 `www`。改 DNS 或加 301 轉址都救不了——TLS 握手在 HTTP 之前。
2. **內部 IIS 主機 `temp.url`（Apex One 主控台，4343 埠，無 AD）**：原憑證自簽且無 SAN → 自建內部根 CA 簽發伺服器憑證，用戶端信任根 CA 一次即可；換證後出現 Mixed Content，以 CSP `upgrade-insecure-requests` 處理。

> 有憑證 ≠ 被信任；被信任 ≠ 名稱相符。Chrome 只看 SAN。

## 一、核心觀念

| 觀念 | 說明 |
|------|------|
| 有憑證 ≠ 被信任 | 瀏覽器看簽發者是否在「受信任的根憑證」清單 |
| 自簽憑證 | 簽發者是自己，每台電腦須個別信任 |
| SAN 必須有 | Chrome 只看 SAN 不看 CN；無 SAN 即使信任仍報名稱不符 |
| SAN 列出所有輸入名稱 | 如 `temp.url`、FQDN、IP |
| 根 CA ≠ 伺服器憑證 | 用戶端信任根 CA（`.cer`，無私鑰）；IIS 綁定伺服器憑證（`.pfx`，含私鑰） |
| 公開 CA 不簽內部名稱 | 單一標籤名稱（如 `server01`）、`.local` 只能用內部 CA |
| 憑證檢查在 HTTP 之前 | 301 轉址救不了憑證錯誤 |

## 二、案例一：外部網站 SAN 缺 www

**排查**
1. `openssl s_client -connect www.temp.url:443 -servername www.temp.url | openssl x509 -noout -text` → SAN 只有 `DNS:temp.url`
2. `Resolve-DnsName`：裸網域 A → `203.0.113.10`；`www` CNAME → 裸網域，同 IP。DNS 無誤（HiNet 代管設定一致）

**結論**：重簽憑證，SAN 同時含裸網域與 `www`（或含裸網域的萬用字元憑證）。CNAME 改 A 記錄、加 301 轉址都無效。

**雜訊可忽略**：`unable to get local issuer certificate`（Windows openssl 無 CA bundle）、`errno=10054`（未送 HTTP 請求被斷線）。

## 三、案例二：內部 IIS 主機建內部根 CA

### 3.1 診斷與方案
- 原憑證 `CN=temp.url` 自簽、無 SAN（2025/9/17–2028/9/16）→ 必須重簽
- 無 AD → 無法 GPO 派送；公開 CA 不簽 `temp.url` → **自建內部根 CA**
- 優點：用戶端只信任根 CA 一次，伺服器憑證換新不必重發

### 3.2 方式 A：PowerShell（系統管理員）

```powershell
# 根 CA（10 年）
$root = New-SelfSignedCertificate -Type Custom -Subject "CN=HS Internal Root CA" `
  -KeyUsage CertSign,CRLSign -KeyAlgorithm RSA -KeyLength 4096 -HashAlgorithm SHA256 `
  -KeyExportPolicy Exportable -CertStoreLocation Cert:\LocalMachine\My `
  -NotAfter (Get-Date).AddYears(10) `
  -TextExtension @("2.5.29.19={critical}{text}ca=true")

# 伺服器憑證（1 年）；SAN 列全部名稱
$srv = New-SelfSignedCertificate -Type Custom -Subject "CN=temp.url" -DnsName "temp.url" `
  -Signer $root -KeyAlgorithm RSA -KeyLength 2048 -HashAlgorithm SHA256 `
  -KeyExportPolicy Exportable -CertStoreLocation Cert:\LocalMachine\My `
  -NotAfter (Get-Date).AddYears(1)

# 匯出根憑證（不含私鑰）給用戶端
Export-Certificate -Cert $root -FilePath C:\hs-root.cer
```

加 FQDN：`-DnsName "temp.url","temp.公司網域"`；加 IP：`-TextExtension @("2.5.29.17={text}DNS=temp.url&IPAddress=192.168.x.x")`。

### 3.3 方式 B：XCA（圖形介面）

- **資料庫**：File → New DataBase，設密碼並備份（根 CA 私鑰在內）
- **根 CA**：New Certificate → *Create a self signed certificate*、Template `[default] CA` → CN `HS Internal Root CA`、RSA 4096 → Type = Certification Authority、10 年
- **伺服器憑證**：New Certificate → *Use this Certificate for signing* 選根 CA、Template `[default] HTTPS_server` → CN `temp.url`、RSA 2048 → **SAN** `DNS:temp.url,DNS:temp.公司網域,IP:192.168.1.10`、≤ 1 年
- **匯出**：伺服器憑證 → PKCS #12（`.pfx`）給 IIS；根 CA → PEM/DER（`.crt`/`.cer`，無私鑰）給用戶端

### 3.4 驗證

`openssl x509 -in temp.url.crt -noout -text`，檢查：SAN 含 `DNS:temp.url`、EKU = TLS Web Server Authentication、`CA:FALSE`、Issuer ≠ Subject、效期合理。

### 3.5 部署
1. IIS 管理員 → Server Certificates → Import `.pfx`
2. 站台 → Bindings → https（4343）換新憑證
3. 用戶端：`Import-Certificate -FilePath .\hs-root.crt -CertStoreLocation Cert:\LocalMachine\Root`
4. **完全關閉 Chrome 重開**；Firefox 另需匯入或開 `security.enterprise_roots.enabled`
5. 更換前備份原綁定與憑證

## 四、換證後版面跑掉：Mixed Content

- **現象**：鎖頭出現但版面跑掉；F12 → Network 見 `styles.css` 失敗，Request URL 為 `http://temp.url/faq/dist/styles.css`
- **原因**：頁面在 `https://temp.url:4343`，CSS 走 `http://`（80 埠）→ 被 Mixed Content 規則封鎖。先前憑證不受信任時似乎未觸發封鎖（推測）
- **處理**：IIS 站台 → HTTP Response Headers → `Content-Security-Policy: upgrade-insecure-requests`，瀏覽器自動改走 `https://temp.url/...`（443）
- **前提**：443 也能提供該資源且綁定新憑證（SAN 含 `temp.url`）
- **注意**：資安產品管理介面，改 IIS 設定可能不受原廠支援或被更新覆蓋，先備份並以原廠文件為準

## ⚠️ 常見錯誤

- 把伺服器憑證誤當根 CA 匯入用戶端 → 判斷法：根憑證的「核發對象」與「發行者」**都是根 CA 名稱**；核發對象是 `temp.url` 就是伺服器憑證
- 以為改 DNS 或加 301 轉址能修好憑證名稱錯誤
- 憑證只有 CN、沒有 SAN
- 只換了 4343 的綁定，忘了 443
- 換證後沒完全重開 Chrome
- 忘記伺服器憑證約 1 年到期（瀏覽器最長接受約 398 天）
- 根 CA 私鑰未離線保管——外洩即可簽任何內部信任的憑證

## 檢查清單

- [ ] SAN 涵蓋所有使用者會輸入的名稱
- [ ] 伺服器憑證由內部根 CA 簽發，非自簽
- [ ] IIS 匯入含私鑰的 `.pfx`
- [ ] 根憑證（無私鑰）已匯入各用戶端「受信任的根憑證授權單位」
- [ ] Chrome 已完全重開
- [ ] 所有 https 綁定（含 443）都換新憑證
- [ ] F12 Network 無 Mixed Content 紅字
- [ ] 已備份原綁定、根 CA 資料庫／`.pfx`
- [ ] 已設續簽提醒

## 常用指令

```powershell
Resolve-DnsName temp.url -Type A
Resolve-DnsName www.temp.url
Get-ChildItem Cert:\LocalMachine\My | fl Subject,DnsNameList,NotAfter
openssl s_client -connect temp.url:4343 -servername temp.url
```

## 與 Wiki 其他節點的對應

| 節點 | 關聯 |
|------|------|
| [[AI投資日報系統]] | 同屬 wiki 中的技術實作節點（自動化系統 vs 基礎設施維運） |
| [[零的零次方]] | 同一種排查思維：表面矛盾（DNS 對、憑證卻錯）通常是某個前提沒檢查——憑證檢查發生在 HTTP 之前 |
| [[vCenter6.0_STS簽名憑證更新]] | 同一套 PKI 觀念的另一面：內建 CA（VMCA）根憑證到期引發的連鎖失效與原地替換 |

## 關聯（Links）

### 相關節點
- [[AI投資日報系統]] — 另一個技術實作節點
- [[零的零次方]] — 「先檢查前提」的排查思維
- [[vCenter6.0_STS簽名憑證更新]] — VMCA 根憑證到期後的 STS 簽名憑證修復

### 上層概念
- 無（目前為 wiki 中第一個資安／基礎設施節點）

### 下層概念
- 無
