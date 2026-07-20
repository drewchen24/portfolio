# Drew Chen - Portfolio

- 個人作品集網站，展示 UI Design、Graphic Design 與 Web Design 相關作品。

# Demo

## Node.js 版本

- 專案的 Node.js 版本需為 v18 以上

## 開發環境建置

### 安裝套件

```bash
npm install
```

## 執行開發模式

```bash
npm run dev
```

## 使用技術

- HTML
- SCSS
- Vite
- EJS
- Bootstrap
- Swiper

## 資料夾結構

```text
portfolio /
├── assets
| ├── images // 圖片放置處
| ├── fonts // 非系統文字
| └── scss // SCSS 的樣式放置處，每個頁面獨立一個 scss
| ├── base
| ├── components
| ├── layout
| └── utils
├── components // 元件放置處
├── layout // ejs 模板放置處
├── package-lock.json
├── package.json
├── pages // 頁面放置處
| └── portfolio // 作品集頁面放置處
└── vite.config.js

### 注意事項

- 已將 pages 資料夾內的 index.html 預設為首頁，建議不要任意修改 index.html 的檔案名稱
```
