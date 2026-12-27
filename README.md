# 商品介紹網站

這是一個使用 Astro 建立的添友實業公司介紹網站，內容存放在 `src/data/`，並已預留 Pages CMS 設定。

## 本機預覽

```bash
pnpm install
pnpm dev
```

## 建置

```bash
pnpm build
```

## 修改商品

每個商品是一個 JSON 檔案，例如 `src/data/products/ceramic-cup.json`。將專案上傳到 GitHub 後，在 Pages CMS 連接該 repository，即可透過表單修改商品名稱、介紹、價格與圖片。

Pages CMS 設定在根目錄的 `.pages.yml`，公司資訊與商品內容都可以從 CMS 修改，圖片會上傳到 `public/images/`。

首頁背景影片會從 `public/videos/hero.mp4` 或 `public/videos/hero.mov` 載入。網站會以靜音、循環播放方式載入；沒有影片時會顯示預設圖片。正式發布建議使用 MP4（H.264），因為各瀏覽器對 MOV 的支援程度不同。

## 發布到 GitHub Pages

專案內已提供 `.github/workflows/deploy.yml`。將 repository 的 Pages 設定為 **GitHub Actions** 後，推送到 `main` 分支就會自動建置和發布。

如果 repository 不是 `帳號.github.io` 這種根網域，發布前還需要在 `astro.config.mjs` 設定正確的 `site` 與 `base`，以配合 repository 名稱。
