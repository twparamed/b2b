# EMS 保背計畫 團隊版

給沒有 Claude 帳號的講師、助教、行政使用：手機開個人連結，就能看課表與辦課地圖、回覆出勤意願、勾選籌備待辦。

```
Claude 版（秘書長）──「同步團隊版」──▶ Google 雲端硬碟「保背團隊版同步」資料夾
                                              ▲            │
                                              │            ▼
                         GitHub Pages 團隊版 ◀──▶ Apps Script API（state.json、回覆檔）
```

- `docs/`：GitHub Pages 靜態網頁（不含任何資料）。
- `gas/Code.gs`：Apps Script 後端，讀寫雲端硬碟資料夾裡的檔案。

## 一次性設定

1. **Apps Script**
   1. 開 <https://script.google.com> → 新專案，名稱「保背團隊版 API」。
   2. 把 `gas/Code.gs` 全部貼上（取代原本內容），儲存。
   3. 上方函式選 `setup` → 執行 → 依指示授權 Google 雲端硬碟。
   4. 右上「部署」→「新增部署作業」→ 類型選「網頁應用程式」：執行身分「我」、存取權「所有人」→ 部署。
   5. 複製「網頁應用程式網址」（`https://script.google.com/macros/s/…/exec`）。
2. **GitHub Pages**
   1. 把 `docs/config.js` 的 `api` 改成上一步的網址。
   2. 推上 GitHub 公開 repo，Settings → Pages → Source 選 `main` 分支、`/docs` 資料夾。
3. **Claude 版** → 「團隊版」分頁 → 設定 → 填團隊版網址 → 按「同步團隊版」→ 複製每位講師的個人連結傳給本人。

## 日常使用

- 新增或修改課程後，在 Claude 版按「同步團隊版」。同一個按鈕也會把團隊版的回覆收回來。
- 連結外流：在 Claude 版按「重發」，再同步一次，舊連結即失效。

## 安全

- repo 只有程式碼，沒有課表或名冊；資料只在你的雲端硬碟。
- 團隊版不提供 Email、電話、身分證等個資，只有姓名與課程資訊。
- 沒有個人連結的人打開網頁看不到任何資料。
