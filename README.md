# MeetAIStudio 官方網站

這是 **MeetAIStudio** 工作室的官方靜態網站專案，透過 **GitHub Pages** 進行託管與發佈。

- 🌐 **網站網址**：<https://meetaistudio.github.io>
- 📦 **專案倉庫**：<https://github.com/MeetAIStudio/MeetAIStudio.github.io>

---

## 📁 專案架構

為了配合 GitHub Pages 靜態網站的部署規範，專案採用根目錄直接發佈的結構：

```text
MeetAIStudio.github.io/
├── index.html          # 網站首頁（GitHub Pages 預設入口）
├── 404.html            # 自訂 404 錯誤頁面
├── .nojekyll           # 停用 Jekyll 建置，避免底線開頭的資源被忽略（選用）
├── CNAME               # 自訂網域設定檔（若未來有綁定專屬網域時使用）
├── assets/             # 靜態資源目錄
│   ├── css/            # 樣式表（如 style.css）
│   ├── js/             # 腳本檔案（如 main.js）
│   └── images/         # 圖片、Logo 與圖示素材
└── README.md           # 專案說明文件
```

> **架構注意事項**：
> - 所有站內資源引用建議使用**相對路徑**（例如 `./assets/css/style.css`），確保在本地與線上環境皆能正常載入。
> - 檔名與資料夾建議統一使用小寫英文與連字號（`-`），避免因 GitHub Pages（Linux 環境）區分大小寫而導致破圖或 404。

---

## 🚀 本地開發與預覽

由於本專案為純靜態網站，可直接在本地啟動簡易 HTTP 伺服器進行預覽：

```bash
# 1. 複製專案
git clone https://github.com/MeetAIStudio/MeetAIStudio.github.io.git
cd MeetAIStudio.github.io

# 2. 啟動本地伺服器（擇一）
python3 -m http.server 8000
# 或使用 Node.js
npx serve .
```

啟動後於瀏覽器開啟 `http://localhost:8000` 即可預覽。

---

## 🌐 GitHub Pages 部署方式

本專案為組織／個人主站倉庫（`MeetAIStudio.github.io`）：

1. 將修改提交並推送至預設分支（目前為 `master`）：
   ```bash
   git add .
   git commit -m "Update website content"
   git push origin master
   ```
2. 前往 GitHub 專案頁面的 **Settings → Pages**。
3. 在 **Build and deployment** 中，將 Source 設為 **Deploy from a branch**，並選擇對應分支（`master`）與 `/ (root)` 目錄。
4. 等待數分鐘後，即可透過 <https://meetaistudio.github.io> 瀏覽最新版本的網站。

---

## 📬 聯絡我們

- **工作室名稱**：MeetAIStudio
- **聯絡信箱**：`your-email@example.com`（請替換為實際信箱）
- **社群連結**：（可在此補充 GitHub、Instagram、LinkedIn 等連結）

---

## 📄 版權聲明

© MeetAIStudio. All rights reserved.
