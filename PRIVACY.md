# 用量監控隱私權政策 · Usage Glance Privacy Policy

適用版本 1.0.3。生效日期：2026 年 12 月 1 日（台北時間）。公開網頁與本文件內容一致。

## 繁體中文（台灣）

用量監控（Usage Glance）只使用你在 Chrome 的現有登入工作階段讀取 ChatGPT Codex 與 Grok Bot 用量，並在本機顯示剩餘百分比、重置倒數與（若你開啟）低用量提醒。網站權限限於 chatgpt.com、cursor.com 與 grok.com，僅用於讀取用量與重置資訊。你不必提供 API 金鑰。

**ChatGPT Codex：**透過 chatgpt.com 的既有登入，讀取五小時與每週用量及重置時間。請求使用 ChatGPT 同源的用量介面（`wham/usage`）。若需要工作階段存取權杖，只暫存在記憶體中發出該次請求，不會寫入擴充功能儲存空間。

**Grok Bot：**讀取每週方案用量百分比、方案名稱、重置時間，以及本月額外用量金額。主要方式是讀取已登入的 `https://grok.com/dashboard`。若已有儀表板分頁，會直接讀取該分頁。若沒有，且你未在設定中關閉背景同步，擴充功能會每隔 3 分鐘（可改為 3 至 30 分鐘）在背景短暫開啟一個非前景儀表板分頁，讀取後只關閉它自己開啟的分頁。若偵測到登入或驗證頁，會改為至少 15 分鐘後再試，並在畫面顯示該狀態。必要時可能向 cursor.com 發出最後備援的用量請求。

Cookie 由 Chrome 隨已登入請求管理。擴充功能不會儲存 Cookie、存取權杖、帳戶識別碼、帳戶雜湊、姓名、電子郵件、網址查詢參數或 API 金鑰。

Chrome 的本機儲存空間保留設定、用量數字、方案名稱、讀取狀態、更新及重置時間、避免重複通知所需的紀錄，以及上次成功的 Grok 用量（讀取失敗時可顯示「上次同步」）。擴充功能會在工作階段儲存空間暫存自己開啟的分頁 ID，以便自動關閉。診斷預設關閉；開啟後只在本機保留最近的狀態及已遮蔽的預覽。

資料不會販售、分享給廣告或分析服務，或傳送至開發者。擴充功能沒有分析追蹤、自有後端（不會接收用量或帳號資料）或遠端程式碼。公開的隱私權政策網站是靜態頁面，不會從擴充功能接收任何資料。

你可以在設定停用個別監控來源、Grok 背景儀表板同步或桌面通知。移除擴充功能會清除其本機資料。

## English

Usage Glance (用量監控) reads ChatGPT Codex and Grok Bot usage through your existing Chrome session and shows remaining percentages, reset countdowns, and optional low-usage alerts on your device. Host access is limited to chatgpt.com, cursor.com, and grok.com and is used only to read usage and reset information. You do not enter an API key.

**ChatGPT Codex:** Using your existing chatgpt.com session, the extension reads five-hour and weekly usage and reset times. The request uses ChatGPT’s same-origin usage API (`wham/usage`). If a session access token is needed, it is held in memory for that request only and is not written to extension storage.

**Grok Bot:** The extension reads weekly plan usage percent, plan name, reset time, and additional usage for the month. The primary method is your signed-in `https://grok.com/dashboard`. If a dashboard tab is already open, the extension reads from that tab. If not, and background sync is left on, it briefly opens one inactive dashboard tab every 3 minutes by default (configurable from 3 to 30 minutes), then closes only the tab it opened. If a sign-in or verification page is detected, retries slow to at least 15 minutes and the UI shows that state. A last-resort usage request may be made to cursor.com if needed.

Chrome manages cookies included with signed-in requests. The extension does not store cookies, access tokens, account identifiers, account hashes, names, email addresses, URL query parameters, or API keys.

Chrome local storage holds settings, usage numbers, plan labels, fetch status, update and reset times, records used to avoid repeat notifications, and the last successful Grok reading so a failed refresh can still show a “last synced” value. The extension temporarily records its own tab ID in session storage for cleanup. Diagnostics are off by default; if enabled, they keep the latest status and a redacted preview on the device.

The extension does not sell or share this data with advertisers or analytics services, and it does not send it to the developer. It has no analytics, no developer backend that receives usage or account data, and no remote code. The public privacy policy site is a static page and does not receive data from the extension.

You can turn off individual sources, Grok background dashboard sync, and desktop notifications in settings. Removing the extension clears its locally stored data.
