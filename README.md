# AI假投資網站風險辨識助手（GitHub Pages 固定資料版）

## 部署
1. 在 GitHub 建立公開 Repository，例如 `fraud-detection-ai`。
2. 上傳此資料夾內的 `index.html`、`style.css`、`script.js`、`investment.json`、`blocked.json`、`data-info.json` 到 Repository 根目錄（不要只上傳 ZIP）。
3. Repository → Settings → Pages → Build and deployment → Deploy from a branch → `main` / `(root)` → Save。
4. 開啟 `https://你的帳號.github.io/fraud-detection-ai/`。

## 資料
- 來源：政府資料開放平臺 https://data.gov.tw/dataset/160055 與 https://data.gov.tw/dataset/176455。
- 由使用者提供的兩份完整CSV轉成靜態JSON，並按網域去除重複；原始紀錄數與不重複網域數不同。
- 本版不會自動更新。若要更新，需重新取得官方CSV並重建JSON。
- 完整網域精確比對，不作模糊判斷；查無紀錄不代表安全。
- 目前為官方名單查詢程式，不是訓練完成的AI模型。
- 一鍵撥打165使用 `tel:165`，需要使用者自行確認撥出。

## 本機預覽
可在資料夾內執行 `python -m http.server 8000`，然後開啟 `http://localhost:8000`。直接雙擊HTML可能因瀏覽器安全限制無法讀取JSON。
