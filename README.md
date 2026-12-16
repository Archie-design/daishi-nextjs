# 顧客評論小助手（daishi-nextjs）

「大師修」店家的 Google Maps 評論小幫手。前台給來店顧客用：掃 QR Code、點選服務與滿意點，由 Gemini 產生評論草稿，複製後導去 Google Maps 貼上。後台給店家管理者用：管理前台選項、看評論紀錄、下載 QR Code；系統另外定時監控新評論，低分時寄 Email 示警並附 AI 回覆草稿，每週寄摘要報告。

線上網址：https://daishi-nextjs.vercel.app（後台 `/admin`）

## 主要功能

- **前台評論產生**（`/`、`/api/reviews/generate`）：顧客選服務、品牌、滿意點、語氣 → Gemini 產生 3 則草稿 → 複製後彈窗引導到 Google Maps。
- **後台**（`/admin`，`src/middleware.ts` 以 JWT Cookie 保護，未登入導到 `/admin/login`）：
  - 選項管理（新增、刪除、恢復預設）— `/api/options`
  - 評論記錄與篩選 — `/api/reviews`
  - 店內 QR Code 下載 — `/api/qrcode`
  - 修改登入密碼（bcrypt 雜湊存在試算表）— `/api/auth/*`
  - Gemini 用量與估算費用 — `/api/usage`
- **評論監控**（`/api/cron/monitor`）：自動選來源 — 有 Business Profile 帳號／地點 ID 就用 Business Profile API（全部評論），否則用 Places API（最新 5 則）；新低分評論寄示警信並附 Gemini 回覆草稿。
- **每週報告**（`/api/cron/weekly`）：近 7 天評論由 Gemini 摘要後寄出。
- Gemini 模型依序嘗試 `gemini-3.5-flash-lite` → `gemini-3.5-flash` → `gemini-flash-lite-latest`（`src/lib/gemini.ts`）。

## 技術棧

- Next.js 16.2.2（App Router，`src/`）、React 19.2.4、TypeScript 5、Tailwind CSS 4
- `googleapis` ^171.4.0（Sheets 當資料庫）、Gemini REST API
- `bcryptjs` ^3.0.3、`jose` ^6.2.2（後台登入）、`nodemailer` ^8.0.4（Gmail SMTP）、`qrcode` ^1.5.4
- 沒有資料庫服務，資料全部存在 Google 試算表

## 本機開發

```bash
npm install
npm run dev           # http://localhost:3000
npm run build
npx tsc --noEmit      # 型別檢查
node scripts/setup-sheets.mjs   # 初始化試算表工作頁（Config、Reviews）
node scripts/test-email.mjs     # 測試寄信（待確認用法）
```

環境變數（放 `.env.local`，repo 沒有 `.env.example`）：

| 名稱 | 用途 |
|---|---|
| `GOOGLE_SHEETS_ID` | 當資料庫的試算表 |
| `GOOGLE_SERVICE_ACCOUNT_EMAIL`、`GOOGLE_SERVICE_ACCOUNT_PRIVATE_KEY` | 讀寫試算表的服務帳戶 |
| `GEMINI_API_KEY` | Gemini API |
| `JWT_SECRET` | 後台登入 JWT 簽章 |
| `CRON_SECRET` | 保護 `/api/cron/*`（`Authorization: Bearer`） |
| `GOOGLE_MAPS_API_KEY`、`GOOGLE_PLACE_ID` | Places API 監控來源 |
| `GOOGLE_BUSINESS_ACCOUNT_ID`、`GOOGLE_BUSINESS_LOCATION_ID` | Business Profile API 監控來源（需白名單，選用） |
| `NEXT_PUBLIC_MAPS_URL` | 前台導向的 Google Maps 評論網址 |
| `NOTIFY_EMAIL_USER`、`NOTIFY_EMAIL_PASS`、`NOTIFY_EMAIL_FROM`、`NOTIFY_EMAIL_TO` | Gmail SMTP 寄件帳號、應用程式密碼、寄件者、收件者 |

## 資料／部署重點

- Google 試算表兩個工作頁：
  - `Config`：key/value 設定（`adminPassword` 雜湊、`lastScanTime`、`options` JSON）
  - `Reviews`：評論紀錄（reviewId、reviewer、rating、text、date、replied、alertSent）
  - 評論日期一律存 ISO 8601 字串，週報篩選依賴這個格式。
- 後台有預設密碼（`src/app/api/auth/login/route.ts`），`Config` 的 `adminPassword` 清空時會退回預設，上線後務必改密碼。
- Vercel Cron（`vercel.json`）：`/api/cron/monitor` 每天 01:00 UTC（台灣 09:00）、`/api/cron/weekly` 每週一 01:00 UTC。
- GitHub Actions（`.github/workflows/review-monitor.yml`）：每小時第 17 分呼叫一次監控 API，使用 repo secret `CRON_SECRET`。
- 手動觸發 Cron 的 curl 範例見 `CLAUDE.md`。

## 相關文件

- 開發指引：`CLAUDE.md`、`AGENTS.md`
- 管理者操作手冊：`管理者操作手冊.md`（另有 PDF 版）
- 功能優化路線圖：`功能優化路線圖.md`
