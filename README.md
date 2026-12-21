[README.md](https://github.com/user-attachments/files/36673778/README.md)
# ROXANE Commission Studio

A local-first commission management app for artists and illustrators on Windows.

繁體中文介面 · Windows 分享測試版 · 可輸出中英文報價單

[下載最新分享版](https://github.com/BuriDumpling/roxane-commission-studio/releases/latest) · [所有版本](https://github.com/BuriDumpling/roxane-commission-studio/releases)

> 在 Releases 的 **Assets** 選擇檔名以 `ROXANE-Studio-Windows-` 開頭的 ZIP。GitHub 自動產生的 Source code 壓縮檔不含安裝包。首次發行前，下載頁可能尚未開放。

## 從接單到交稿

- **今日工作**　今天有動筆就能打卡。按工作名稱可開啟委託詳情，另外更新製作進度。
- **排單與交稿**　查看接單量、製作看板、交稿月曆與逾期提醒。
- **客戶與委託**　整理客戶、需求、修改紀錄、價目表與交稿方式。
- **報價與付款**　支援 TWD、EUR、USD、JPY，提供手動或自動匯率，可列印中英文報價單。
- **工作室設定**　自訂名稱、日夜模式、主色與總覽排列。

## 第一次使用

1. 準備 Windows 10 或 11、Windows PowerShell、瀏覽器與 [Node.js 24](https://nodejs.org/)。安裝包未內含 Node.js。
2. 完整解壓 ZIP，在解壓後的資料夾雙擊 `Install-or-Update.cmd`。
3. 從桌面 **ROXANE - Studio Share** 開啟，建立工作室名稱、帳號及 15 至 128 字元的密碼。若設定頁關閉，重新雙擊捷徑即可。
4. 新工作室是空白的。先在「委託價目表」新增一個項目，再建立第一筆委託。
5. 在系統匣右鍵選「立即備份」。關閉瀏覽器後，工作室仍可在背景執行。需要完全關閉時選「結束工作室」。

## 更新與回復

每次登入時，程式會依上次成功檢查的時間決定是否查詢新版，間隔 24 小時。也可在「本機帳號」選「檢查更新」。後端的成功結果最多快取 24 小時。通知只會開啟發行頁，需自行下載、安裝。

先儲存變更並立即備份，關閉工作室分頁，再從系統匣結束分享版。解壓新版 ZIP，執行 `Install-or-Update.cmd`。跨版更新會先備份已設定的工作室。若出現 STOP，請保留訊息，不要手動覆蓋資料庫。

有前一版且資料相容時，結束工作室後可執行 `Rollback.cmd` 切回上一版程式。要還原委託資料，請用系統匣的「備份紀錄與還原」。

## 資料存放與連線

每個 Windows 使用者有一套本機分享版。使用同一個 Windows 帳戶會共用該工作室。安裝位置在 `%LOCALAPPDATA%\ROXANE-Share`，資料庫在 `Data`，備份在 `Backups`。請另存重要備份，並妥善保護裝置。登入密碼不會加密資料庫，沒有雲端密碼重設服務。

程式透過本機位址 `http://127.0.0.2:49326/` 開啟。自動匯率會查詢 [ExchangeRate-API](https://www.exchangerate-api.com/)，可在報價設定關閉。更新檢查會查詢 GitHub Releases。兩項查詢均不附帶工作室帳號、密碼、客戶或委託內容。

請勿在公開問題回報中附上資料庫、備份、密碼或未遮蔽的客戶資訊。

## 試用狀態

本版仍待 Windows 實機確認桌面捷徑與系統匣操作。建議先用測試資料完成啟動、備份與重新登入，再加入正式委託。

內附 Space Grotesk 與 Lucide 的授權說明，見安裝包的 `App/public/FONT-LICENSE.txt` 及 `App/public/ICON-LICENSE.txt`。
