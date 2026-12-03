# AI Usage Glance · 隱私權政策 / Privacy Policy

適用版本 1.0.5、1.0.6、1.0.7、1.0.8 與 1.0.9 / Applies to versions 1.0.5, 1.0.6, 1.0.7, 1.0.8 and 1.0.9 · 2026 年 12 月 3 日（台北時間）

## 繁體中文（台灣）

AI Usage Glance 使用你在 Chrome 的既有登入工作階段讀取 ChatGPT Codex、Grok Bot、Gemini 與 Claude 的用量，在本機顯示剩餘百分比與重置倒數。桌面低用量通知預設開啟，可在設定關閉。網站權限限於 chatgpt.com、grok.com、gemini.google.com 和 claude.ai。你無需提供 API 金鑰。

- **ChatGPT Codex** 透過 chatgpt.com 的用量介面讀取五小時與每週用量及重置時間，以及目前剩餘的用量點數（credits）餘額與是否無限，並顯示在卡片上。工作階段存取權杖和帳戶識別碼只暫存在記憶體，用於送給 ChatGPT 的用量請求標頭。
- **Grok Bot** 從已登入的儀表板讀取每週用量百分比、方案、重置時間、本月額外用量的美元金額，以及目前剩餘的儲值餘額（美元），並顯示在卡片上。讀取器也可偵測儀表板成功載入的帳務端點，必要時在同一網站發出用量請求。
- **Gemini** 讀取預設 Google 帳戶的五小時與每週用量百分比、重置時間及方案。只在預設帳戶的 `https://gemini.google.com/usage` 用量頁面讀取標示的用量欄位（1.0.6 起不再檢查 `/u/<數字>/usage` 或含 `authuser` 的次要帳戶頁面；先前版本檢查後會丟棄該讀數），並檢查大小受限的同源回應是否包含用量資料。同步只會採用無帳戶索引的既有用量分頁，或由擴充功能開啟並導向預設帳戶的分頁。 從 1.0.9 起，擴充功能會優先使用你在 Chrome 的既有 Google 登入狀態，從 service worker 向 gemini.google.com 發出一次唯讀的背景請求（不含 authuser，不讀取 cookie 內容），只解析五小時與每週用量百分比及重置時間；失敗時才改用既有的用量分頁或（若你開啟背景同步）暫時的非前景分頁。遇到限流時會暫停並保留上次讀數，重試時間與失敗次數只存在本機。
- **Claude** 讀取已登入的 claude.ai 用量回應，取得五小時、每週及個別模型的百分比、重置時間和方案。組織識別碼只在查詢該組織用量期間存在記憶體。

Chrome 管理已登入請求的 Cookie。擴充功能不會儲存 Cookie、存取權杖、帳戶或組織識別碼、帳戶雜湊、姓名、電子郵件、網址查詢參數或 API 金鑰。

Chrome 本機儲存空間保留設定、語言和展開偏好、用量、方案、讀取狀態、觀測與重置時間，以及避免重複通知的紀錄。暫時讀取失敗時可顯示上次成功的用量。Grok 的額外用量美元金額和最近驗證的無查詢參數帳務端點路徑會保留在本機。Grok 診斷預設關閉。開啟後會在本機保留最近的結果、回應類型與狀態、已遮蔽的預覽和標準化的儀表板或帳務路徑，包含的網址皆不含查詢參數。工作階段儲存空間暫存擴充功能開啟的分頁識別與清理標記。

剩餘儲值餘額與用量點數餘額只會儲存在你裝置的 Chrome 本機儲存空間，與其他用量資料一起保存，用來在畫面上顯示；暫時讀取失敗時可能顯示上次成功的數值。這些金額與點數不會傳給開發者、隱私權政策網站或任何第三方，也不會被販售或用於廣告、信用評估或放貸。擴充功能不會讀取付款方式、卡號、帳單地址或交易紀錄，也不會讀取 ChatGPT 錢包餘額或 OpenAI API 平台額度。沒有新增網站權限：仍僅限 chatgpt.com、grok.com、gemini.google.com 與 claude.ai。

你可在設定停用個別來源。停用後，擴充功能停止從該網站讀取資料，包括已開啟的分頁。你也可以分別關閉 Grok 和 Gemini 的背景分頁同步。開啟背景同步時，擴充功能可在沒有可讀取分頁時短暫開啟非前景分頁，僅關閉仍由擴充功能管理的分頁。Grok 預設每 3 分鐘同步（可設為 3 至 30 分鐘），Gemini 預設每 15 分鐘（可設為 5 至 60 分鐘）。無痕模式不支援。移除擴充功能會清除該擴充功能的本機資料。

擴充功能只向各第一方服務發出用量所需的請求，不會將用量或帳號資料傳給開發者或隱私權政策網站，也不會販售這些資料。擴充功能沒有分析追蹤、自有資料接收後端或遠端程式碼。

**Chrome 線上應用程式商店「有限使用」聲明：** AI Usage Glance 對所接收資訊的使用，遵守 [Chrome 線上應用程式商店使用者資料政策](https://developer.chrome.com/docs/webstore/program-policies/user-data-faq)，包含「有限使用」（Limited Use）要求。使用者資料僅用於提供擴充功能的單一用途（在本機顯示 AI 服務的用量），不會販售，不會用於廣告、信用評等或貸款判斷，除法律要求或為遵循適用法規外，也不會傳輸給第三方。

## English

AI Usage Glance reads ChatGPT Codex, Grok Bot, Gemini, and Claude usage through your existing Chrome sessions. It shows remaining percentages and reset countdowns on your device. Desktop low-quota notifications are on by default and can be turned off in Settings. Host access is limited to chatgpt.com, grok.com, gemini.google.com, and claude.ai. You do not need to supply an API key.

- **ChatGPT Codex** reads five-hour and weekly usage and reset times from ChatGPT’s usage API, as well as the current remaining usage-credit balance (and whether it is unlimited), and shows that balance on the card. The session token and ChatGPT account ID are held only in memory for the headers of the first-party usage request.
- **Grok Bot** reads weekly usage, plan, reset time, monthly additional usage in US dollars, and the current remaining prepaid balance (US dollars) from the signed-in dashboard, and shows that balance on the card. It can recognize successful dashboard billing routes and make a same-origin usage request when necessary.
- **Gemini** reads the default Google account’s five-hour and weekly usage, reset times, and plan. On the default account’s exact Usage limits page `https://gemini.google.com/usage`, it reads labeled quota fields and checks bounded same-origin responses for usage data. Starting with 1.0.6 it no longer inspects secondary-account pages (`/u/<digits>/usage` or `authuser` URLs); earlier versions inspected them and discarded the reading. Sync uses an unindexed open usage page or a tab the extension opens and identifies as resolving to the default account. From 1.0.9 the extension first makes one read-only background request from its service worker to gemini.google.com using your existing Google sign-in in Chrome (no authuser parameter; cookie contents are never read), and parses only the five-hour and weekly usage percentages and reset times. Only if that fails does it fall back to an already-open usage page or, if you enabled background sync, a briefly opened inactive tab. After rate limiting it pauses and keeps the last reading; retry times and failure counts stay on your device.
- **Claude** reads signed-in claude.ai usage responses for five-hour, weekly, and per-model percentages, reset times, and plan. The organization ID stays in memory for that organization’s usage request.

Chrome manages cookies on authenticated requests. The extension does not store cookies, access tokens, account or organization IDs, account hashes, names, email addresses, URL queries, or API keys.

Chrome local storage holds settings, language and expansion preferences, quotas, plan labels, read statuses, observation and reset times, and notification history. A temporary read failure may leave the last successful quotas available on screen. Grok’s dollar-denominated additional usage and most recently verified query-free billing endpoint path stay on the device. Grok diagnostics are off by default. When enabled, they keep the latest result, response type and status, redacted preview, and canonical dashboard or billing paths locally. Those URLs have no queries. Session storage temporarily tracks extension-opened tabs and cleanup markers.

The remaining prepaid balance and usage-credit balance are stored only in Chrome local storage on your device, together with the other usage readings, so they can be displayed; a temporary read failure may show the last successful value. These amounts are not sent to the developer, the privacy policy site or any third party, and are not sold or used for advertising, creditworthiness or lending. The extension does not read payment methods, card numbers, billing addresses or transaction history, and does not read the ChatGPT wallet balance or OpenAI API platform credit. No new host permissions were added: access remains limited to chatgpt.com, grok.com, gemini.google.com and claude.ai.

Disabling a source stops the extension from reading that site, including in existing tabs. You can separately disable Grok and Gemini background tab sync. When background sync is enabled and there is no readable tab, the extension can briefly open an inactive tab and closes it only while it still owns it. Grok defaults to a 3-minute interval (configurable from 3 to 30 minutes) and Gemini to 15 minutes (5 to 60 minutes). Incognito is unsupported. Uninstalling the extension clears its local data.

The extension sends usage requests only to the relevant first-party services. It does not send usage or account data to the developer or the privacy policy site, or sell that data. It has no analytics, developer backend that receives user data, or remote code.

**Chrome Web Store User Data Policy: Limited Use.** The use of information received by AI Usage Glance adheres to the [Chrome Web Store User Data Policy](https://developer.chrome.com/docs/webstore/program-policies/user-data-faq), including the Limited Use requirements. User data is used only to provide the extension’s single purpose of showing AI service usage on your device. It is not sold, not used or transferred for advertising, creditworthiness, or lending purposes, and not transferred to third parties except as necessary to comply with applicable law.
