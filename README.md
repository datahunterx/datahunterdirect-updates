# 數據獵手 iPhone 小工具

在 iPhone 主畫面或鎖定畫面查看推薦榜、異常警報和趨勢訊號。需要 Scriptable 和數據獵手會員帳號。

- [推薦榜 v13 下載](https://raw.githubusercontent.com/datahunterx/datahunterdirect-updates/main/%E6%95%B8%E6%93%9A%E7%8D%B5%E6%89%8B.scriptable)
- [異常警報 v15 下載](https://raw.githubusercontent.com/datahunterx/datahunterdirect-updates/main/%E6%95%B8%E6%93%9A%E7%8D%B5%E6%89%8B%E7%95%B0%E5%B8%B8%E8%AD%A6%E5%A0%B1.scriptable)
- [數據獵手訊號 v5 下載](https://raw.githubusercontent.com/datahunterx/datahunterdirect-updates/main/%E6%95%B8%E6%93%9A%E7%8D%B5%E6%89%8B%E8%A8%8A%E8%99%9F.scriptable)

首次使用請匯入「數據獵手訊號」。已安裝「數據獵手趨勢訊號」的會員可以繼續使用原腳本與自動更新，不必重新下載。Parameter 留空預設 15m，支援互動的中型及大型小工具可點 5M 或 15M 切換。填入 5m 或 15m 可固定時框。具數據訊號權限的會員可在支援互動的中型或大型小工具點擊「趨勢訊號」切換到「數據訊號」，再次點擊標題即可切回。兩種尺寸共用選擇，小型和鎖定畫面維持趨勢訊號。中型及大型採用較大字體，顯示最新三筆進行中訊號的入場、止盈及止損價格。滿三筆時會收起結單列。行情隨 iOS 排程更新，缺少近期報價時顯示「—」。百分比為相對入場價的價格漲跌幅，做空時價格下跌也顯示負值。

三款小工具新增「霧面玻璃」和「透明」，共八款佈景。可從 Scriptable 的佈景主題選單選擇，支援互動的中大型小工具也能點 Logo 輪替。原生透明需要 iOS 27.2 以上和支援此功能的 Scriptable，其他環境使用深色漸層。

三款小工具可分開安裝和更新。已安裝自動更新版的用戶，可在 Scriptable 分別執行已安裝的腳本，選「檢查更新」，下載完成後再各執行一次。若要測試自動更新，請保留原來的腳本。

新版共用小工具登入。舊登入仍有效時會嘗試自動轉移，若提示登入，請在 Scriptable 內重新登入。從任一新版小工具登出，其他共用登入的小工具也會登出。

如果你已在使用支援自動更新的舊名稱腳本，可以繼續使用，不需重新匯入。

三款更新後會在版本落後或更新失敗時顯示更新入口，並自動重試。

## 推薦榜安裝或從舊版升級

1. 安裝 [Scriptable](https://apps.apple.com/tw/app/scriptable/id1405459188)，再[下載數據獵手.scriptable](https://raw.githubusercontent.com/datahunterx/datahunterdirect-updates/main/%E6%95%B8%E6%93%9A%E7%8D%B5%E6%89%8B.scriptable)。如果 Safari 顯示文字，長按下載連結並選擇下載連結檔案。
2. 在「檔案」中分享給 Scriptable 並匯入，點「數據獵手」執行。若跳出網路提示，允許連線到 raw.githubusercontent.com 讀取更新，以及 www.datahunterx.com 讀取會員資料及榜單。請只在 Scriptable 內的登入視窗輸入帳密。
3. 新增 Scriptable 小工具，或長按既有小工具並選「編輯小工具」。Script 選「數據獵手」，Parameter 可填 15m、1h、4h，留空預設 1h。若桌面有多個小工具，每個都要指定新腳本。
4. 有效登入、佈景與時框設定可沿用。請勿在舊版清除此機登入。登入後，在 Scriptable 執行「數據獵手」，點「檢查更新」確認版本。若已下載新版，再執行一次即可套用。

小型顯示多空各第一名。中大型各顯示最多三名，支援互動時點 Logo 可切換佈景，右上角可切換時框。

會員到期時，小工具會停止取得新榜單。看到到期提示後，點擊開啟網站，登入後到「我的」查看續訂。網站原有的續訂寬限期不適用於小工具。續訂完成且登入仍有效時，下次刷新會恢復顯示。實際刷新時間由 iOS 安排。

## 更新方式

首次執行及其後每隔至少六小時，在腳本執行時檢查一次更新。實際刷新由 iOS 排程。首次執行時請保持網路連線，以取得最新的簽署版本。一般功能更新不需要再匯入。更換安裝程式、驗簽金鑰或下載位址時可能需要重新匯入。

只安裝通過 Ed25519 簽章驗證的較新版本。無法下載時繼續使用已安裝的程式。更新請求不附帶會員帳號、密碼或工作階段。請勿將帳密或腳本內的工作階段傳給他人。

此儲存庫只提供安裝檔及更新，不提供行情資料。驗簽使用 [TweetNaCl.js 1.0.3](https://github.com/dchest/tweetnacl-js)。
