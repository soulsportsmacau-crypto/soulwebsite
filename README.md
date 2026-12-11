# SOUL 運動裝備電商 Web App

使用 **Google Apps Script (`Code.gs`)** 與單頁式響應式前端 (**`index.html`**，Vue 3 + Tailwind CSS + Chakra Petch & Noto Sans TC) 建構的科技運動風電商網站。

支援 **分離式部署（推薦：`index.html` 上傳 GitHub Pages + `Code.gs` 作為純 API 後端）**，亦相容傳統內嵌於 GAS 專案內的部署方式。

---

## 檔案說明

- `Code.gs`：Google Apps Script 後端程式（支援 `doGet` / `doPost` JSON REST API、前台資料讀取、`LockService` 防超賣結帳、Drive 私人收據上傳/讀取、庫存回補、`MailApp` 通知、圖片同步與工作表範本初始化）。
- `index.html`：單頁式 RWD 前端（透過 `GAS_API_URL` 串接 GAS API，含高對比紅/黑/白設計、三組內建紅白雙色科技運動風 SVG 圖示 `tchoukball` / `jumprope` / `shield`、購物車抽屜、MPay/銀行轉帳雙模式結帳、Canvas 圖片壓縮、暗黑科技風後台管理）。

---

## 分離式部署流程（GitHub Pages + GAS 後端，推薦）

此架構讓前端 (`index.html`) 獨立託管於 GitHub，日後修改版面只需 `git push` 即可自動更新，不需重新部署 GAS 後端。

### 1. 部署 Google Apps Script 純 API 後端
1. 開啟你的 Google Apps Script 專案，**僅需貼入 `Code.gs`**（不需建立 `index.html`）。
2. 在 `Code.gs` 頂部填入 `SHEET_ID`、`PRODUCT_FOLDER_ID` 與 `RECEIPT_FOLDER_ID`。
3. 確認 Drive 權限：
   - 商品圖（`PRODUCT_FOLDER_ID`）、Logo、收款 QR Code 資料夾設為「**知道連結的任何人皆可檢視**」。
   - 付款截圖資料夾（`RECEIPT_FOLDER_ID`）保持**私人**即可（後台透過後端 API 安全轉檔顯示）。
4. 在編輯器執行一次 `syncDriveImagesToSheet()` 完成授權（若為全新空白試算表，可先執行一次 `setupSoulSheetsTemplate()` 建立工作表與範例資料）。
5. 點擊「部署」→「新增部署作業」→ 類型選「**網頁應用程式**」：
   - 執行身分：**我**
   - 誰可以存取：**所有人**（必須設為所有人，GitHub Pages 前端才能跨網域呼叫 API）
6. 複製產生的 **網頁應用程式網址**（格式為 `https://script.google.com/macros/s/.../exec`）。

### 2. 上傳 `index.html` 至 GitHub Pages
1. 開啟 `index.html`，找到頂部 `<script>` 區塊內的 `GAS_API_URL`：
   ```javascript
   const GAS_API_URL = 'https://script.google.com/macros/s/你的部署ID/exec';
   ```
2. 將 `index.html` 推送至 GitHub Repository。
3. 至 GitHub Repository 的 **Settings → Pages**，選擇分支（例如 `main` / `/ (root)`）啟用 GitHub Pages，即可透過 `https://<你的帳號>.github.io/<repo名稱>/` 正式存取！

> **CORS 技術說明**：`index.html` 對寫入/後台請求採用 `Content-Type: text/plain;charset=utf-8` 傳送 JSON 至 `doPost(e)`，藉此避開瀏覽器不支援 GAS 的 `OPTIONS` preflight 檢查，確保跨網域請求穩定運作。

---

## Google Sheets 工作表欄位規格

1. **`Categories`**
   - 欄位：`分類名稱`、`英文副標`、`圖示類型` (`svg` / `drive` / `lucide`)、`圖示內容`、`排序`
   - 內建 `svg` 圖示：`tchoukball`（君子球）、`jumprope`（跳繩）、`shield`（護具）
2. **`Products`**
   - 欄位：`商品ID`、`運動分類`、`商品名稱`、`款式群組`（選填）、`顏色規格`（選填）、`色碼`（選填）、`價格`、`庫存`、`圖片FileID`、`規格與解說`、`上架狀態` (`上架`)
   - *同款多色合併規則*：將同一款型的不同顏色各填一列，在 `款式群組` 填入相同代號（如 `JR-VELOCITY`），並填寫 `顏色規格`（如 `極致黑`、`速度紅`）與選填 `色碼`（如 `#E60012`），前台即會自動合併為同一張商品卡並支援按鈕切換顏色與圖片；單色商品留空即可。
   - *圖片同步規則*：將商品圖上傳至 `PRODUCT_FOLDER_ID`，檔名設為「`商品ID.jpg`」或「`商品名稱.png`」，執行 `syncDriveImagesToSheet()` 即可自動寫入 `圖片FileID`。
3. **`Orders`**
   - 欄位：`訂單編號`、`下單時間`、`顧客姓名`、`聯絡電話`、`收貨地址`、`購買明細`、`總金額`、`付款方式`、`付款截圖FileID`、`訂單狀態`
4. **`Settings`**（兩欄 Key-Value 格式）
   - `Brand_Logo_FileID`
   - `Bank_QRCode_FileID`
   - `Bank_Info`
   - `MPay_QRCode_FileID`
   - `MPay_Info`
   - `Admin_Password`
