# VideoVault：短影片收藏 SOP

```
手機 / 公司電腦 / 私人電腦                       私人電腦（本地）
┌───────────────────────┐   videos.json   ┌──────────────────────────────┐
│ 管理網站 (GitHub Pages) │ ─────────────▶ │ 本地下載站 (start.bat)        │
│ index.html             │ ◀───────────── │ 勾選 → 依平台自動分派下載      │
│ 貼網址 → 加入清單        │  標記「已下載」  │ FB→fdown  IG→saveclip         │
└───────────────────────┘                 │ Threads→threadsdownloader    │
                                          │ YouTube→genyoutube.online    │
                                          └──────────────────────────────┘
```

| 檔案 | 用途 |
|---|---|
| `index.html` | 管理網站（發佈到 GitHub Pages） |
| `videos.json` | 影片清單資料（由網站透過 GitHub API 讀寫） |
| `common.js` / `style.css` | 兩個網站共用 |
| `manifest.webmanifest` / `sw.js` / `icon.svg` | 讓手機可「加到主畫面」並出現在分享選單 |
| `local-downloader/` | 本地下載站（`start.bat` 啟動，需要 Python 3） |

## 一次性設定

### 1. 建立 GitHub 儲存庫並開啟 Pages
1. 在 GitHub 建立新的 repo（例如 `video-vault`），把本資料夾全部推上去。
2. repo → **Settings → Pages** → Source 選 `Deploy from a branch`，Branch 選 `main` / `(root)`。
3. 幾分鐘後網站位於 `https://<帳號>.github.io/video-vault/`。

> 免費帳號的 Pages 需要 public repo，也就是清單內容別人看得到（只有網址和備註）。
> 若介意，可以用 private repo + 私有 Pages（需 GitHub Pro），或乾脆不開 Pages、在各電腦用本機開啟 `index.html`。

### 2. 建立 Token（寫入用）
GitHub → Settings → Developer settings → **Fine-grained tokens** → Generate new token
- Repository access：**Only select repositories** → 選 `video-vault`
- Permissions → Repository permissions → **Contents：Read and write**

### 3. 在管理網站設定
開啟管理網站 → 右上「設定」→ 填入帳號、repo、Token、裝置名稱 → 儲存。
接著在「設定碼」區塊按「複製目前的設定碼」，傳給自己的其他裝置 / 本地下載站貼上即可。

### 4. 手機：加到主畫面
- **Android（Chrome）**：開啟管理網站 → 選單「安裝應用程式」。之後在 FB / IG / Threads / YouTube 按「分享」→ 選 **VideoVault**，網址會自動帶入。
- **iPhone（Safari）**：分享 →「加入主畫面」。iOS 不支援網頁出現在分享選單，請「複製連結」後開 VideoVault 按「貼上剪貼簿」。

### 5. 電腦：書籤小工具
設定 → 「電腦版書籤小工具」，把按鈕拖到書籤列；看影片時點一下就會帶著網址開啟管理網站。

### 6. 本地電腦：安裝「自動填入」擴充功能（Chrome / Edge）
網頁基於安全限制，無法直接把網址填進 fdown / saveclip / threadsdownloader 的輸入框，所以用一個小擴充功能來做。
1. 網址列輸入 `chrome://extensions`（Edge 為 `edge://extensions`）。
2. 開啟右上（Edge 在左下）的 **開發人員模式**。
3. 按 **載入未封裝項目**，選擇本專案的 `browser-extension` 資料夾。

之後本地下載站開啟下載網站時，網址會自動填好，下載鈕會閃爍，按一下即可。
（為了尊重網站的機器人驗證，擴充功能只填入、不代按下載。）

## 日常流程（SOP）
1. **看到想收藏的影片** → 分享 / 複製連結 → 在管理網站「加入清單」（可加備註）。
2. **回到私人電腦** → 點兩下 `local-downloader/start.bat`，瀏覽器會自動開啟本地下載站。
3. 勾選要下載的影片 → **下載所選**：
   - **yt-dlp 全自動**：背景下載到下載資料夾（依平台分子資料夾），完成後自動標記「已下載」。
   - **下載網站（FB / IG / Threads）**：自動開啟對應網站並填好網址（需安裝擴充功能，否則按 `Ctrl+V` 貼上）→ 按下載 → 回來按「✓ 完成，下一部」。
     網站不能用時按「✗ 這個不行，換 ○○」，會自動改開下一個來源。
   - **Parabolic（YouTube 備用，預設停用，可到「下載來源」啟用）**：自動開啟 Parabolic 並複製網址 → 在 Parabolic 按新增下載 → 回來按「完成」。
4. 已下載的影片在各裝置都會顯示「已下載・私人電腦」，不會重複下載或搞不清楚在哪台。

## 所有影片集中在一個地方
所有影片都放在 **儲存資料夾\<平台>\**。預設是 Windows 的「下載」資料夾（例如 `下載\instagram\`）；可在本地下載站「設定 → 影片儲存資料夾」按「瀏覽…」改到任何地方，選好的位置會記在本機，下次啟動沿用。右上「開啟資料夾」可直接打開。

| 下載方式 | 怎麼集中 |
|---|---|
| yt-dlp 全自動 | 直接存進儲存資料夾 |
| 下載網站（fdown、SaveClip…） | 按「✓ 完成」後，程式會到瀏覽器「下載」資料夾找出**開啟網站之後**新下載的影片，等下載完成再自動搬進儲存資料夾的平台子資料夾（可在設定關閉） |
| Parabolic | 開啟 Parabolic 後，程式會盯著檔名帶有 `[影片ID]` 的檔案（在「下載」資料夾或儲存資料夾），下載完成就自動搬到 `youtube` 子資料夾並標記為已下載，不必回頁面按完成（本地下載站的頁面要開著） |


## 下載來源管理
本地下載站右上角 **「下載來源」**：每個平台可以有多個來源（下載網站、Parabolic、yt-dlp 全自動）。

- **啟用 / 停用**：勾選框。預設已放入幾個驗證過可連線的備用站（SnapSave、FDownloader、FastDL、SSSInstagram、Threadster、SaveThr），預設停用。
- **新增網站**：填名稱與網址即可。輸入框 / 下載鈕的「選擇器」可留空，擴充功能會自動找網址輸入框。
  網址中可用 `{url}` 代入影片網址（適用支援網址參數的網站）。
- **自動排序（預設開啟）**：依「最近 20 次成功率」與「連線檢查」排序，第一名就是下載時使用的來源。
  - 成功率來自：按「完成」＝成功、按「換下一個來源」＝失敗、yt-dlp 的實際下載結果。
  - 連線檢查：程式啟動時自動檢查，也可按「重新檢查連線」。連不上的來源會被大幅降分。
  - 關閉自動排序時，依你用 ↑↓ 排的順序。
- yt-dlp 下載失敗時，下載卡片會出現「改用其他來源」，一鍵改用網站下載。

> 系統不會自動上網搜尋並加入新的下載站：這類網站常夾帶惡意廣告或假下載鈕，新站請自己確認可信後再加入。

IG 有時需要登入才能下載：設定 → 進階的「登入 cookies 來源瀏覽器」選 `firefox`（Chrome / Edge 在執行中時 cookies 檔會被鎖住，較容易失敗）。
更新擴充功能後，要到 `chrome://extensions` 對「VideoVault 自動填入」按一下重新載入 ⟳。

## 資料格式（`videos.json`）
```json
{
  "version": 1,
  "updatedAt": "2026-09-27T08:00:00.000Z",
  "videos": [
    {
      "id": "m1abc2def",
      "url": "https://www.instagram.com/reel/XXXX",
      "platform": "instagram",
      "note": "料理",
      "addedAt": "2026-09-27T07:00:00.000Z",
      "addedFrom": "手機",
      "status": "pending | downloaded",
      "downloadedAt": null,
      "downloadedOn": null,
      "file": null
    }
  ]
}
```
網址加入時會去掉追蹤參數（`igsh`、`fbclid`、`si`…），YouTube 的 `youtu.be` 統一轉成 `watch?v=`，以避免同一支影片重複收錄。

## 把本地下載站搬到別的位置 / 別台電腦
`local-downloader` 資料夾可以**整個複製**到任何地方單獨執行（先在原位置執行過一次 `start.bat`，資料夾裡才會有 `common.js`、`style.css`、`icon.svg` 這三個共用檔的副本）。

| 檔案 | 說明 |
|---|---|
| `start.bat`、`server.py`、`index.html` | 程式本體，必要 |
| `common.js`、`style.css`、`icon.svg` | 共用檔副本，必要（啟動時自動從專案根目錄更新） |
| `config.json` | 這台電腦的設定（儲存資料夾、下載來源），可一起帶走 |
| `stats.json` | 下載來源成功率紀錄，可一起帶走 |

搬到新位置或新電腦後要注意：
- 需要安裝 **Python 3**；YouTube 預設用網站下載，不需要 Parabolic；但 yt-dlp 全自動會用 Parabolic 內附的 yt-dlp 與 ffmpeg，要用它就保留 Parabolic。
- GitHub 設定（含 Token）存在 `local-downloader/config.json`（不會上傳到 GitHub），瀏覽器資料被 CCleaner 等清掉也不受影響；複製資料夾時一起帶走 `config.json` 就不用重設。換電腦時到「設定」貼一次**設定碼**即可。
- `config.json` 裡的儲存資料夾若在新電腦不存在，請到「設定」重新選。
- 之後程式有更新時，複製出去的那份不會自動更新，要重新複製。

## 檔名規則
歸檔時檔名會改成 **「日期 備註」**，例如 `2026-10-04 蛋炒飯.mp4`（日期是下載當天；可在「設定」關閉）。
- 備註取自管理網站清單上那筆影片的備註；檔名不能用的符號（`/ : ? *` 等）會換成空白。
- 同一天同備註會自動加 `(2)`、`(3)`。
- 沒寫備註：網站下載的檔案保留原檔名並在前面加日期；yt-dlp 則用「上傳日期 影片標題 [ID]」。
- Parabolic 下載的檔案由 Parabolic 自己命名，不受此規則影響。
