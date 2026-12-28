# Octoffice（繁體中文）

[English](../../README.md) · [한국어](README.ko.md) · [简体中文](README.zh-CN.md) · **繁體中文** · [日本語](README.ja.md) · [Español](README.es.md) · [Français](README.fr.md) · [Português (Brasil)](README.pt-BR.md) · [Deutsch](README.de.md) · [Русский](README.ru.md) · [Українська](README.uk.md) · [Türkçe](README.tr.md)

**一款用來打造專屬 AI 團隊的 PC 應用程式：把 Claude、ChatGPT、Gemini、DeepSeek 等 AI 依你想要的架構編排。**

> **這是免費預覽版（測試版本）。** 應用程式仍在開發中，功能與畫面會經常變動，也可能有錯誤。正式版的價格與條款可能與預覽版不同。

## 什麼是 Octoffice？

Octoffice 是一款 Windows PC 應用程式，可以**像安排公司部門一樣編排多個 AI**，例如 Claude、ChatGPT/Codex、Gemini 和 DeepSeek。我們計畫持續增加可連接的 AI。

- **自訂架構：** 建立部門資料夾，在裡面放入主管聊天與成員聊天，再於每個成員聊天底下加入執行實際工作的聊天。就像畫組織圖一樣組成團隊。
- **每個位置用合適的 AI：** 為每個聊天選擇適合其工作的 AI，並可隨時更換。
- **主管分派工作：** 主管 AI 向下層聊天下達指示，對方會立即開始工作，完成後自動往上回報。工作可以逐層往下交辦，也可以同時交給多個聊天。
- **重要的事由你決定：** AI 之間傳遞的指示不等於你的核准。預設情況下，上傳、傳送、付款和刪除前會先詢問你。詢問的範圍取決於你選擇的權限模式以及設為「Always allow」的操作；在「Ignore permissions」模式下，大多數操作會直接執行而不詢問。
- **各自保有脈絡：** 每個聊天都有自己的對話紀錄與工作資料夾。
- **一個畫面，還有手機：** 一眼看出誰在工作、誰在等待核准，也能用手機查看與核准。
- **應用程式不收費（預覽版）：** Octoffice 使用你既有的各 AI 訂閱、點數或 API 金鑰，應用程式本身不需另外付費。

### 架構範例

```
📁 我的公司
 ├─ 🧑‍💼 業務主管 (Claude)
 │
 ├─ 📁 行銷團隊
 │   ├─ 🧑‍💼 行銷主管 (Claude)
 │   ├─ ✍️ 部落格負責人 (Gemini)
 │   │   └─ 🛠 部落格文章撰寫 (DeepSeek)
 │   └─ 🎬 YouTube 負責人 (Claude)
 │       ├─ 🛠 腳本撰寫 (Claude)
 │       └─ 🛠 縮圖製作 (Gemini)
 │
 └─ 📁 開發團隊
     ├─ 🧑‍💼 開發主管 (Claude)
     └─ 📱 購物 App 負責人 (Claude)
         ├─ 🛠 App 開發 (Codex)
         └─ 🛠 App 審查 (Gemini)
```

指示往下傳達，回報往上送回。

## 下載

請在[下載頁面（Releases）](https://github.com/RyanLRyou/octoffice/releases)取得最新版本。

| 檔案 | 說明 |
|---|---|
| `Octoffice-PC-r169-….exe` | Windows PC 應用程式 |
| `Octoffice-Phone-….apk` | Android 手機應用程式（選用） |

## 系統需求

- Windows 10 或 11（64 位元）。沒有顯示卡或顯示卡驅動程式有問題時，會改用 CPU 繪製畫面（標題列顯示「WARP」，速度可能稍慢）。
- 你想使用的 AI 的帳號（訂閱、點數或 API 金鑰）：Claude、ChatGPT、Gemini、DeepSeek 等至少一個
- 使用手機應用程式時：一支 Android 手機

## 安裝與首次執行

1. 從下載頁面下載 PC 版 `.exe` 檔並執行。
2. 由於應用程式尚未進行程式碼簽署，Windows 可能會顯示「Windows 已保護您的電腦」警告。請按「其他資訊」，再按「仍要執行」。
3. 在第一個畫面中，按下要使用的 AI 的「Sign in」，會開啟該公司的官方登入頁面。如果缺少所需的 AI 工具，應用程式會引導你安裝。
4. 應用程式畫面提供 12 種語言（與本 README 相同）。除英文與韓文外，均為 AI 翻譯的初稿。初次啟動時依照 Windows 語言，可在 設定 › 畫面語言（Settings › Display language）中變更。

## 手機應用程式（選用）

1. 從下載頁面下載 `.apk` 檔並安裝到手機。可能需要允許安裝未知來源的應用程式。
2. 在 PC 應用程式中開啟 Settings › Phone & other PCs，按下「Start remote connection」。
3. 用下列任一方式配對。
   - **QR 碼：** 按下「Connect with the phone QR」，用手機相機對準 PC 畫面上的 QR 碼。
   - **USB：** 用 USB 連接手機並允許 USB 偵錯，然後按下「Send the invitation to the Galaxy connected by USB」。
4. 開啟「Connect from anywhere」後，即使手機不在同一個 Wi-Fi 也能連線。

## 如果你用過更早的預覽版（r169-273 或更早）

- 首次執行新的 PC 版本時，資料會複製到新資料夾（`%LOCALAPPDATA%\Octoffice`）。舊資料夾（`%LOCALAPPDATA%\WoneLabsWorkspace`）會保留，不會刪除。
- 手機應用程式已更名，因此**需要安裝新的手機應用程式並重新配對。** 確認新的應用程式正常後，再移除舊的。

## 資料與隱私

- 對話與設定只儲存在你的 PC（`%LOCALAPPDATA%\Octoffice`），不會傳送到開發者的伺服器。
- 開啟「Connect from anywhere」後，手機連線可能會經過公用中繼伺服器。內容已加密，中繼伺服器無法讀取。喚醒手機的通知只傳送訊號，不含對話內容。
- 登入由各 AI 公司的官方工具處理。應用程式僅在查看或使用 Claude 用量重設額度時讀取 Claude Code 儲存的登入資訊，只傳送給 Anthropic，不會另行儲存。如果你新增其他帳號，其登入檔案會儲存在你 PC 上的應用程式資料夾中。
- 你傳送給 AI 的內容適用該 AI 公司的條款與隱私權政策。

## 預覽版使用條款

- 本預覽版免費提供，供個人測試使用，**依現狀提供，不作任何保證。**
- 對於因使用本應用程式造成的資料遺失或損害，開發者不負責任。請自行備份重要檔案。
- 請勿重新散布、販售、反編譯或修改安裝檔。如要分享，請提供本儲存庫的網址。
- 預覽版可能會在未另行通知的情況下變更或終止。

## 聯絡方式

如有問題或建議，請在本儲存庫的 [Issues](https://github.com/RyanLRyou/octoffice/issues) 留言。Issues 對所有人公開，請遮蔽個人資訊與截圖中的敏感內容。

---

© WoneLabs. 本儲存庫僅包含安裝檔，不公開原始碼。
