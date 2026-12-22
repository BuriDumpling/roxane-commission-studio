# ROXANE Commission Studio

A local-first commission management app for artists and illustrators on Windows.

**Windows x64 分享版 · 繁體中文介面 · 中英文報價單**

從第一次報價到最後交稿，在同一個工作室整理客戶需求、安排進度、記錄付款。每個 Windows 使用者有自己的工作室，委託資料保存在電腦上。

[下載最新分享版](https://github.com/BuriDumpling/roxane-commission-studio/releases/latest) · [所有版本](https://github.com/BuriDumpling/roxane-commission-studio/releases) · [更新紀錄](CHANGELOG.md)

> 展開發行頁的 **Assets**，下載檔名以 `ROXANE-Studio-Setup-` 開頭的 **.exe**。例如 v1.2.2.2 的安裝檔是 `ROXANE-Studio-Setup-v1.2.2.2.exe`。GitHub 自動產生的 Source code 壓縮檔不含安裝程式。首次發布前，最新版本連結可能尚未開放。

## 從接單到交稿

- **今日工作**　今天有動筆就能打卡。按工作名稱可開啟委託詳情，另外更新製作進度。
- **排單與交稿**　查看接單量、製作看板、交稿月曆與逾期提醒。
- **客戶與委託**　整理客戶、需求、修改紀錄、價目表與交稿方式。
- **報價與付款**　支援 TWD、EUR、USD、JPY，提供手動或自動匯率，可列印中英文報價單。
- **工作室設定**　自訂名稱、日夜模式、主色與總覽排列。

## 第一次使用

適用於 Windows 10 或 11（x64）。需要 .NET Framework 4.8、Windows PowerShell 和 [Microsoft Edge WebView2 Runtime](https://developer.microsoft.com/microsoft-edge/webview2/)。安裝程式已內含 Node.js 24。

1. 下載安裝檔與同一版的 `SHA256SUMS.txt`。目前安裝檔未加數位簽章，請核對來源及下方的校驗碼。若不一致，請停止安裝。
2. 執行安裝檔，選擇「開始安裝」。從開始功能表或桌面捷徑開啟分享版。
3. 設定工作室名稱、本機帳號與 15 至 128 個字元的密碼。
4. 新工作室是空白的。先在「委託價目表」新增一個項目，再建立第一筆委託。

<details>
<summary>如何核對安裝檔的 SHA-256？</summary>

在下載資料夾開啟 PowerShell，執行下列指令。若下載其他版本，請替換檔名。

```powershell
Get-FileHash -Algorithm SHA256 -Path ".\ROXANE-Studio-Setup-v1.2.2.2.exe"
```

將輸出的 Hash 與 `SHA256SUMS.txt` 中同一檔名旁的 64 位英數字逐一比對。英文字母大小寫不影響結果。

</details>

## 帳號與密碼復原

**保持登入**　只在自己的電腦勾選「保持登入 30 天」。按「鎖定」即可取消。若多人共用電腦，建議各自使用不同的 Windows 帳戶。

**綁定 Google 帳號（選用）**　請在仍記得工作室密碼時完成綁定。無須建立 Google Cloud 專案或下載 JSON。

1. 在「系統設定」選「綁定 Google 帳號」，輸入目前的工作室密碼。
2. 在瀏覽器完成 Google 授權，回到工作室核對電子郵件地址。
3. 選「確認綁定」，確認設定頁已顯示綁定的信箱。

**忘記密碼**　登入畫面選「忘記密碼？」→「使用 Google 重設密碼」，以原先綁定的 Google 帳號完成驗證，再回到工作室設定新密碼。若曾儲存舊密碼，請一併更新。

Google 綁定只用於驗證身分。換電腦或遺失資料時，仍需使用自己的備份。

## 備份、更新與還原

在「系統設定」→「桌面設定」可調整每日檢查更新、每日及結束時自動備份，以及關閉視窗後是否留在系統匣。收到更新通知後，請自行下載及安裝。

### 更新既有工作室

1. 儲存變更，右鍵點擊 Windows 系統匣的分享版圖示，選「立即備份」。從「開啟備份資料夾」確認新備份已建立。
2. 選「結束工作室」。若已啟用背景執行，只關閉視窗仍會留在系統匣。
3. 使用原本的 Windows 帳戶執行新版安裝檔，確認版本後按「更新」。不必先解除安裝。
4. 重新開啟分享版，核對最近的委託、客戶和設定。若原有工作室未被偵測或出現 STOP，請先保留錯誤訊息及備份，避免手動覆蓋資料庫。

| 想做的事 | 操作方式 |
| --- | --- |
| 回到上一版程式 | 結束分享版後，重新執行目前版本的安裝檔。若有前一版且資料相容，選「回退版本」。目前資料會保留。 |
| 還原某個時間點的資料 | 先備份現況，儲存並關閉工作室視窗，從系統匣選「備份紀錄與還原」。確認日期後再還原，以免失去較新的變更。 |

## 資料存放與隱私

按下 **Win + R**，貼上下列路徑即可開啟分享版資料夾。

```text
%LOCALAPPDATA%\ROXANE\Commission Studio\Share
```

`Data` 存放本機資料庫，`Backups` 存放備份。使用同一 Windows 帳戶的人會共用同一份工作室資料。工作室密碼不會加密資料庫，請妥善保護裝置，並將重要備份另存到安全位置。

| 功能 | 連線與資料用途 |
| --- | --- |
| 桌面工作室 | 使用本機位址 `http://127.0.0.2:49326/`。分享安裝程式不會分享你的工作室資料。 |
| Google 身分驗證 | 透過 Google 與 ROXANE 的 Cloudflare Worker 處理授權。本機儲存帳號識別碼與已驗證信箱，不讀取 Gmail 郵件，也不透過此功能上傳委託內容。 |
| 自動匯率 | 向 [ExchangeRate-API](https://www.exchangerate-api.com/) 查詢，可在報價設定關閉。 |
| 更新檢查 | 向 GitHub Releases 查詢版本資訊。 |

回報問題時，請遮住客戶資料及登入畫面的網址。請勿附上資料庫、備份、密碼、驗證碼或憑證。

## 第三方授權

安裝目錄的 `Versions\1.2.2.2\public` 內附 Space Grotesk 的 `FONT-LICENSE.txt` 及 Lucide 的 `ICON-LICENSE.txt`。其他版本請開啟對應版本的資料夾。
