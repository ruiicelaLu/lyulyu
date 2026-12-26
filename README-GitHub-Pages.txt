日系繪本風旅行規劃網站｜GitHub Pages 部署版

此版本可部署至 GitHub Pages，保留原網站設計、功能、預設行程資料，以及 localStorage 資料保存和 PWA 安裝／離線外殼功能。

一、建立 GitHub Repository
1. 登入 GitHub，建立一個新的 Repository。
2. 建議設為 Private 或 Public 均可（GitHub Pages 的免費方案對來源與可見性有方案限制；一般個人免費帳號請使用 Public repository）。
3. 將本資料夾內所有檔案與 icons 資料夾一起上傳到 Repository 根目錄。請保留 index.html、manifest.webmanifest、sw.js、.nojekyll 和 icons 資料夾的相對位置。

二、啟用 GitHub Pages
1. 進入 Repository → Settings → Pages。
2. 在 Build and deployment 的 Source 選擇 Deploy from a branch。
3. Branch 選 main，資料夾選 /(root)，按 Save。
4. 等待 GitHub Pages 部署完成，頁面會顯示網站網址，通常格式為 https://你的GitHub帳號.github.io/Repository名稱/。

三、手機安裝
- iPhone：使用 Safari 開啟 GitHub Pages 網址 → 分享 → 加入主畫面。
- Android：使用 Chrome 開啟網址 → 選單 → 安裝應用程式／加到主畫面。

四、資料保存注意事項
- 行程資料只保存在該裝置、該瀏覽器、該網站來源的 localStorage，不會自動同步到其他裝置。
- 請固定使用同一個 GitHub Pages 網址。更換 Repository 名稱、GitHub 帳號或自訂網域，可能使瀏覽器將它視為不同網站，原本資料不會自動出現。
- 更新網站檔案並推送到同一個 Repository／同一個 Pages 網址，通常不會清除 localStorage。
- 請定期使用網站內建的 JSON 匯出功能備份重要行程。瀏覽器資料被清除、裝置遺失或瀏覽器重設時，localStorage 內的資料仍可能遺失。
- Service Worker 只快取網站外殼；地圖、即時匯率、地點搜尋等第三方線上服務仍需要網路。

五、更新方式
直接將修改後的網站檔案提交（Commit）到 main 分支，GitHub Pages 會自動重新部署。請不要刪除或更改既有的 localStorage STORAGE_KEY，否則網站可能無法讀取舊資料。

備註
此套件已使用相對路徑（./），適用於 GitHub Pages 專案子路徑部署。部署後仍請在 iPhone／Android 實機確認安裝與離線開啟行為；本套件尚未替你建立 GitHub Repository 或代為上線。
