# Word King Privacy Policy Website

英文單字王 (Word King) 隱私權政策網站

## 專案說明

這是 Word King 應用程式的隱私權政策網站，提供繁體中文和英文兩種語言版本。

## 檔案結構

```
.
├── index.html              # 主頁（語言選擇頁面）
├── privacy-policy.html     # 繁體中文隱私權政策
├── privacy-policy-en.html  # 英文隱私權政策
├── vercel.json             # Vercel 部署配置
├── package.json            # 專案配置
└── README.md               # 本檔案
```

## 部署到 Vercel

### 方法一：使用 Vercel CLI

1. 安裝 Vercel CLI：
   ```bash
   npm i -g vercel
   ```

2. 在專案目錄中執行：
   ```bash
   vercel
   ```

3. 按照提示完成部署

### 方法二：使用 GitHub 整合

1. 將此專案推送到 GitHub

2. 在 [Vercel Dashboard](https://vercel.com/dashboard) 中：
   - 點擊 "New Project"
   - 選擇你的 GitHub repository
   - Vercel 會自動偵測設定並部署

### 方法三：使用 Vercel Dashboard

1. 登入 [Vercel Dashboard](https://vercel.com/dashboard)
2. 點擊 "New Project"
3. 上傳專案資料夾或連接 Git repository
4. Vercel 會自動部署

## 本地開發

如果需要本地預覽：

```bash
# 使用 serve
npx serve .

# 或使用 Python
python3 -m http.server 8000

# 或使用 Node.js http-server
npx http-server
```

然後在瀏覽器中開啟 `http://localhost:8000`

## 功能特色

- ✅ 響應式設計，支援手機和桌面裝置
- ✅ 雙語支援（繁體中文、英文）
- ✅ 自動語言偵測和重定向
- ✅ 現代化 UI 設計
- ✅ SEO 優化
- ✅ 安全性標頭設定

## 聯絡資訊

如有任何問題，請聯絡：loveguitar668@gmail.com

## 授權

© 2025 Word King. All rights reserved.

