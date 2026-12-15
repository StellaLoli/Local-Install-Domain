# Local-Install-Domain

專為 iOS 本機簽名安裝工具整理的 Loon 直連規則集。

## 📖 專案介紹

部分 iOS 本機簽名工具會透過特定網域連接本機簽名服務，實現應用程式的簽名與安裝。

然而，當 iPhone 開啟 Loon 代理時，這些網域的網路請求可能會被代理規則接管，導致本機簽名服務無法正常連線，進而出現無法安裝、連線失敗等問題。

**Local-Install-Domain** 專案整理了相關本機簽名工具所使用的網域，並提供 Loon 專用直連規則。

透過將這些網域設定為 `DIRECT（直連）`，即可避免相關請求經過代理節點，讓本機簽名安裝服務在開啟 Loon 的情況下仍能正常使用。

## 🛠️ 支援的簽名工具

| 簽名工具 | 對應網域 |
|---|---|
| LCSign | `i.lcsignx.com` |
| SideKite | `lcsk.zhosix.com` |
| MangoSign | `install.mangoapple.cn` |
| MangoSign | `install.mangoios.com` |
| MangoSign | `127-0-0-1.sslip.io` |
| MangoSign | `127.0.0.1.nip.io` |
| MangoSign | `localtest.me` |

## 🚀 使用方法

### 1. 獲取規則

下載或使用以下連結取得本專案的規則檔案：

[Local-Install-Domain.list](https://raw.githubusercontent.com/StellaLoli/Local-Install-Domain/main/Local-Install-Domain.list)

複製規則檔案網址：

```text
https://raw.githubusercontent.com/StellaLoli/Local-Install-Domain/main/Local-Install-Domain.list
```

### 2. 匯入 Loon

開啟 Loon，將本專案的規則檔案加入規則配置，並確保相關網域的策略為 `DIRECT`。

亦可將以下規則加入 Loon 的設定檔：

```ini
DOMAIN,i.lcsignx.com,DIRECT
DOMAIN,lcsk.zhosix.com,DIRECT
DOMAIN,install.mangoapple.cn,DIRECT
DOMAIN,install.mangoios.com,DIRECT
DOMAIN,127-0-0-1.sslip.io,DIRECT
DOMAIN,127.0.0.1.nip.io,DIRECT
DOMAIN,localtest.me,DIRECT
```

### 3. 開啟 Loon 並使用本機簽名

完成規則配置後，即使 Loon 處於連線狀態，相關本機簽名網域的請求也會按照直連策略處理，無須手動關閉代理即可使用支援的本機簽名安裝工具。

## ⚠️ 注意事項

- 本專案專為 iOS 代理工具 Loon 整理，不保證適用於其他代理工具。
- 請確保本機簽名工具已正常啟動，且本機服務可以正常使用。
- 請勿將本專案中的網域設定為代理節點，否則可能影響本機簽名服務的正常連線。
- 如果配置後仍然無法使用，請檢查 Loon 的規則匹配情況、DNS 解析及本機服務狀態。
- 本專案僅提供網域直連規則，不包含簽名服務本身，也不會自動啟動本機簽名服務。

## 🔄 更新日誌

持續整理及更新各類 iOS 本機簽名工具所使用的網域。

歡迎提交 Issue 或 Pull Request，協助補充及完善規則。

## 📄 免責聲明

本專案僅供學習、交流及網路規則配置使用。

本專案不提供任何第三方簽名服務，亦不對相關工具的安全性、穩定性及可用性作出保證。
