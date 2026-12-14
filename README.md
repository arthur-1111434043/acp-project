# ACP Photoshop 學科刷題系統

前後端分離的靜態刷題網頁，可直接部署至 **GitHub Pages** 公開給大家線上刷題。

## 檔案結構

- `index.html`：前端刷題介面（支援章節篩選、隨機題序、選項洗牌、即時對錯/模擬考模式、錯題本、題庫總覽與簡答重點）
- `questions.json`：後端題庫資料（包含 43 題學科選擇題與 4 題簡答重點）

## 如何推上 GitHub 並取得公開網址

1. 在 GitHub 建立一個新的 Repository（例如 `acp-ps-quiz`），設為 **Public**。
2. 將 `index.html`、`questions.json`（以及本 `README.md`）推上該 Repository 的 `main` 分支：
   ```bash
   git init
   git add index.html questions.json README.md
   git commit -m "Initial commit: ACP Photoshop quiz app"
   git branch -M main
   git remote add origin https://github.com/<你的帳號>/acp-ps-quiz.git
   git push -u origin main
   ```
3. 前往 GitHub Repository 的 **Settings → Pages**：
   - **Source** 選擇 `Deploy from a branch`
   - **Branch** 選擇 `main` / `/ (root)`，點擊 **Save**。
4. 等待約 1 分鐘後，頁面頂部就會顯示公開網址：`https://<你的帳號>.github.io/acp-ps-quiz/`。

## 擴充題庫

日後若要新增或修改題目，只需編輯 `questions.json` 並 `git push`，前端網頁不需修改即可自動載入最新題庫。
