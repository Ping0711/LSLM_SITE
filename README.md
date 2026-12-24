# 梨山靈山慈元宮母堂 — 靜態介紹頁

純前端單頁捲動式網站（新中式水墨山水風格），介紹梨山靈山慈元宮母堂與道教文化。

## 檔案
- `index.html` — 完整單頁網站（可直接以瀏覽器開啟預覽，或透過 Fly.io 部署）
- `DESIGN.md` — 本網站設計系統（新中式水墨山水）
- `Dockerfile` — Fly.io 部署用（nginx:alpine 靜態伺服）
- `fly.toml` — Fly.io app 設定（region nrt、256MB、force_https）
- `preview.html` — 供 Claude Artifact 預覽用的骨架版（與 index.html 內容相同，僅去除外層文件包裝）

## 內容待補
所有宮廟具體資訊（歷史、地址、電話、相片等）均以 `【待補：…】` 標記，可直接搜尋 `【待補` 逐一替換為正式內容。

## 部署到 Fly.io（免費）

App 名稱 `lishan-ciyuan-temple`，網址 https://lishan-ciyuan-temple.fly.dev/

```bash
cd D:/projects/LSLM/LSLM_SITE
fly deploy
```

`fly.toml` 與 `Dockerfile` 已放在本資料夾，`fly deploy` 會自動建置 nginx 映像並部署到 Fly.io。

## 本機預覽
直接用瀏覽器開啟 `index.html` 即可，無需伺服器。
