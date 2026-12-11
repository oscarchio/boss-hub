# boss-hub — 澳門雙考備考訓練器

此資料夾可直接放入 `oscarchio/boss-hub` repository 根目錄，作為 GitHub Pages 靜態網站。

## 發布方式

1. 將 `index.html`、`.nojekyll` 與 `README.md` 放在 repository 根目錄。
2. 在 GitHub repository 開啟 **Settings → Pages**。
3. 在 **Build and deployment** 選 **Deploy from a branch**，選擇 `main` 分支及 `/(root)`，然後儲存。
4. 等待 Pages workflow 完成，再由 Pages 設定頁開啟網站。

GitHub Pages 會直接發布 repository 內的靜態 HTML/CSS/JavaScript，不需要 VPS、Node server 或改動 443 端口。

## 私隱及資料保存

- 公開版本沒有預填任何人的身高、起始體重、今日體重或個人訓練成績。
- 使用者填寫的身高、體重、答題紀錄及打卡，只保存於該使用者當前瀏覽器此網站網址的 `localStorage`。
- `localStorage` 不會在手機與電腦之間自動同步。要轉移資料，請在舊裝置按「匯出進度」，再在新裝置按「匯入進度」。
- 匯出的 JSON 可能包含身高、體重及個人備考紀錄，請妥善保管；**不要把個人 JSON、私人文件、密碼、Token 或 API Key 放進 repository**。
- GitHub Pages 是公開網站；請只發布已清除私人資料的程式碼與通用題庫。網站內容可被任何人查看。

## 注意

這是純前端靜態網站，沒有帳戶系統或雲端資料庫。`localStorage` 屬於本機瀏覽器儲存，清除瀏覽器網站資料可能會刪除紀錄，請定期匯出 JSON 備份。
