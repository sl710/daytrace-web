# 日跡 Daytrace 靜態官網護欄 (GEMINI.md)

本專案為純靜態 HTML/CSS 網站（Vercel 自動部署至 `https://daytrace.lowkeylab.app/`），隸屬傘狀品牌 **Lowkey Lab**（客服信箱：`support@lowkeylab.app`）。

## 1. 視覺與檔案規則
- 所有樣式統一寫在 `style.css`，嚴格引用既有 `:root` Design Tokens（`#F7F7F5`、`#FFFFFF`、`#E8E8E3`、`#18181B`、`#71717A`、`#2F5D50`），禁止在 HTML 寫死 inline 色碼。
- 所有 HTML 頁面 `<head>` 必須維持：
  - `<link rel="icon" href="favicon.png" type="image/png" />`
  - `<link rel="stylesheet" href="style.css" />`
- 圖片資產統一放於 `images/`（如未來加入 App 截圖），並補齊 `alt` 文字與適當壓縮。
- 官網已啟用 Vercel `cleanUrls: true`，所有對外網址統一不帶 `.html`。

## 2. 語氣與合規底線
- 使用台灣繁體中文日常慣用語，安靜、克制、留白、不說教。
- 嚴禁「高光」「復盤」「賦能」「破局」「打call」「狠狠」「寶子」等詞與多餘括號英文。
- 嚴禁任何醫療診斷、療效或心理諮商宣稱。
- 商業模式維持單次消耗型能量包（20 點 NT$60 / 60 點 NT$150，不自動續訂）。

## 3. 門別界線與 Git 規範
- **雙向門**（可自主調整）：`index.html` 文案與示範卡片、`support.html` FAQ、`changelog.html`、`style.css` 排版微調。
- **單向門**（強制先給 diff 並經人工核准）：`privacy.html`、`terms.html`、`delete-account.html`（直接關聯雙平台送審合規）。
- **禁止擅自 `git push`**：修改完成後僅提供本機驗證方式與 `git diff --stat`，由使用者確認後再提交推送。
