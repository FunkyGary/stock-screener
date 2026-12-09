---
name: broker-report-scan
description: Use when asked to scan logged-in Taiwan broker research sites (元大 yuanta-consulting.com.tw, 玉山 esunconsulting.com.tw, 永豐 scm.sinotrade.com.tw) for recent stock reports and their target prices, e.g. "看過去三十天哪些標的目標價高於目前20%" or "用 update-target 流程掃這幾個網站".
---

# Broker Report Scan

Extracts rating / current target / previous target from each site's stock reports
in the user's logged-in Chrome. Gating, event shape, merge, test, commit and push
stay in `target-updates` — this skill only covers getting trustworthy rows out of
the sites. Never type credentials; if a page shows 會員登入 / 登入會員，看更多,
ask the user to log in and wait.

## Window

Use the window the user names (e.g. 30 days → today and the previous 30 calendar
days, inclusive). Fall back to `target-updates`' 14-day default only if none is given.

## Per-site extraction

Page text from `get_page_text` / screenshots is slow or empty on these sites. Use the
data paths below and keep JS output small: the browser tool blocks results that
contain raw HTML, URLs with query strings, or script source — return extracted
fields only, in chunks of ~20 rows.

**元大** — `/report/list`, set 發佈日期, tab 台股個股, 每次顯示 30, page through.
- Each `tr[url]` row carries a viewer URL; read only its `sc` param, plus the row's
  評等 / 評等變化 cells. Keep `買進` rows. Pages reload on paging, so accumulate
  in `localStorage`.
- Reports are PDFs. Open any `research.yuanta-consulting.com.tw/customer/view?sc=…&source=yico`
  tab, then for each sc: `GET /YuanTaPublicAPI/api/report/ReportPath?shortcode=<sc>&source=yico`
  → `filePath` basename → `/temp/ProductionYT/<file>.pdf`, read page 1 with the page's
  own `pdfjsLib`. Run the loop as a fire-and-forget async job and poll a counter;
  a single awaited eval over 40+ PDFs times out.
- Page 1 has `目標價 (12 個月 )：NT…` and a `本次 前次` table: `目標價 (NT) <本次> <前次>`.
  `-` as 前次 means 初次報告. 元大快報 often has no 前次 table.

**玉山** — 研究報告 → 產業與個股專區 → 國內個股研究報告 (50/page, items are
`ul.reportList li a.report_title` → `/Report/Attachment/<id>`).
- The rating is in the PDF filename: `HEAD` each attachment and URL-decode
  `Content-Disposition` `filename=` → `YYYYMMDD_玉山投顧_研究報告_<代號名稱>_<評等>[_維持|_調升|_調降].pdf`.
  The suffix is the **rating** change, not the target change. Only `買進` counts;
  `增加持股` and `中立` do not.
- Chrome's PDF viewer exposes no text and the site has no pdf.js. For the buy-rated
  ones, open each attachment, take a screenshot once (forces render), then zoom on
  the top-left box (`買進．…評等 / 目標價 / 收盤價`). 玉山 reports state **no previous target**.

**永豐** — 台股報告 → 個股脈動 (also check 法說特輯); click 載入更多文章 until the
oldest card is before the window. Cards link to `/Article/Inner/<uuid>`.
- `fetch` each article; the body is in embedded JSON `"Contents":"…"` (HTML-escaped),
  plus `"CreateTime"`. Parse the 投資評價與建議 paragraph: rating is its leading
  phrase (維持買進 / 投資建議買進 / 調升至買進 …); target sentence is
  `目標價由 X 元…調整/上修/下修 到/至 Y 元` or just `目標價 Y 元`.

## Classify each buy report

1. Explicit 前次 and 本次 → `raise` if 本次 > 前次; `lower` / `maintain` otherwise
   (these are not stored as raises).
2. No 前次 stated (玉山, 元大快報, 永豐 "目標價上修至 Y") → look up the latest
   earlier event for the same symbol **and firm** in `data/tw_target_events.jsonl`:
   - history target higher → it is a cut: `action: lower`, `previous_target` = that value;
   - history target equal → `maintain`, not stored as a raise;
   - history target lower, or no history at all → `raise` without `previous_target`,
     provided it passes the upside gate. This is the user's standing decision
     (2026-12-09): buy reports with an explicit current target and ≥20% upside count
     even without a stated prior target. If the user says otherwise for a run, exclude them.
3. 初次報告 → same as case 2.
4. Wording like 「目標價調升」 in a filename or headline can refer to the rating; only
   numbers decide the action.

`screener/score.py` only scores events whose `action` is `raise` or missing, so a
wrong `raise` directly affects rankings.

## Hand-off

Pass the classified rows (symbol code, firm `元大`/`玉山`/`永豐`, report date,
rating text, previous/current target, title, report URL) to `target-updates` for the
upside gate, watchlist additions, merge, tests and push. When correcting an existing
event, edit it in place and keep its `event_id` — changing `previous_target` or the
`published_at` timezone changes the computed identity and creates a duplicate.
