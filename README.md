# 梨山靈山慈元宮母堂 — 靜態介紹頁

純前端單頁捲動式網站（新中式水墨山水風格），介紹梨山靈山慈元宮母堂與道教文化。

## 檔案
- `index.html` — 完整單頁網站（可直接部署到 GitHub Pages，或直接以瀏覽器開啟預覽）
- `DESIGN.md` — 本網站設計系統（新中式水墨山水）
- `preview.html` — 供 Claude Artifact 預覽用的骨架版（與 index.html 內容相同，僅去除外層文件包裝）

## 內容待補
所有宮廟具體資訊（歷史、地址、電話、相片等）均以 `【待補：…】` 標記，可直接搜尋 `【待補` 逐一替換為正式內容。

## 部署到 GitHub Pages（免費）

1. 在本資料夾初始化 git 並提交：
   ```bash
   cd D:/projects/LSLM/LSLM_SITE
   git init
   git add index.html DESIGN.md README.md
   git commit -m "Initial temple intro site"
   ```
   （`preview.html` 僅供 Claude 預覽，可一併提交或略過。）

2. 在 GitHub 建立新 repo（例如 `LSLM_SITE`），並推上去：
   ```bash
   git branch -M main
   git remote add origin https://github.com/Ping0711/LSLM_SITE.git
   git push -u origin main
   ```

3. 開啟 GitHub Pages：
   - repo → Settings → Pages
   - Source 選 **Deploy from a branch**，Branch 選 `main` / `/(root)`
   - 儲存後稍等 1–2 分鐘，即可在 `https://Ping0711.github.io/LSLM_SITE/` 看到網站。

## 本機預覽
直接用瀏覽器開啟 `index.html` 即可，無需伺服器。
