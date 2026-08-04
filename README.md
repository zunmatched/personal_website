# personal_website

李伯詮的個人網站：線上履歷 + 作品集 + 部落格。

## 技術棧

- [Astro](https://astro.build)（static site generator，內容導向、預設零 JS）
- Tailwind CSS
- TypeScript

## 專案結構

```text
/
├── public/
├── src/
│   ├── pages/       # 路由（履歷、作品集、部落格）
│   ├── layouts/
│   ├── components/
│   ├── content/      # Content Collections（部落格文章）
│   └── styles/
└── package.json
```

## 指令

| 指令 | 說明 |
| :--- | :--- |
| `npm install` | 安裝依賴 |
| `npm run dev` | 啟動本機開發伺服器（localhost:4321） |
| `npm run build` | 建置到 `./dist/` |
| `npm run preview` | 本機預覽建置結果 |
