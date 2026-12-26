日系繪本風旅行規劃網站｜PWA 部署包

檔案內容
- index.html：原始網站，保留原有版面、功能、名古屋預設資料及資料欄位。
- manifest.webmanifest：手機安裝資訊。
- sw.js：Service Worker，提供網站外殼快取與離線開啟能力。
- icons/：Android、iPhone 與 PWA 圖示。

免費部署（Netlify Drop）
1. 解壓縮整個 travel-planner-pwa.zip。
2. 開啟 https://app.netlify.com/drop
3. 將解壓縮後的 travel-planner-pwa 資料夾整個拖曳上傳（不要只上傳 index.html）。
4. 等待 Netlify 建立網址。之後請固定使用同一個 Netlify 網址，避免更換網域造成瀏覽器本機資料看起來消失。
5. 用手機開啟 HTTPS 網址。

加入 iPhone 主畫面
1. 使用 Safari 開啟網站。
2. 點分享按鈕 → 加入主畫面。
3. 若出現「以網頁 App 方式打開」，請開啟後加入。

加入 Android 主畫面
1. 使用 Chrome 開啟網站。
2. 點選瀏覽器選單 → 安裝應用程式／加到主畫面。

資料保存與重要提醒
- 行程資料存在該裝置、該瀏覽器、該網站網址的 localStorage，不會自動同步到其他裝置。
- 請勿使用無痕模式；清除網站資料、移除瀏覽器資料或更換網站網域，可能使原資料無法讀取。
- 網站更新時，請部署到同一個 Netlify 網址；一般更新 index.html 不會清除 localStorage。
- 原網站內建 JSON 匯出／匯入功能。建議每次旅行重要修改後，使用設定中的 JSON 匯出功能另存備份。
- 本次另加上一份有效資料備份；若主要資料損壞，載入時會嘗試還原上一份備份。此備份仍位於同一瀏覽器，不等於雲端備份。
- Service Worker 只快取網站外殼，不會快取地圖、即時匯率、地點搜尋等第三方 API；離線時這些線上功能無法使用。
- 如需更新 Service Worker 快取版本，請在 sw.js 將 CACHE_NAME 的 v1 改為 v2、v3 等版本後重新部署。

測試建議
第一次上線後，先在手機新增一筆測試行程並重新開啟網站，確認資料仍在；再匯出 JSON 備份。完成後再開始輸入正式旅程資料。
