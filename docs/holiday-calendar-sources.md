# Exchange Holiday Calendar Sources

Official (not third-party aggregator) sources for each exchange's trading-holiday
calendar, used to populate `public/holidays.json`. Recorded so future updates
don't require re-searching from scratch.

**Last researched:** 2026-12-18. Every exchange has now published its 2027
calendar. What's still outstanding is a few half-day *times*: Euronext
Paris/Amsterdam/Brussels and Borsa Italiana (see their rows).

General pattern: most exchanges publish next year's calendar in **Q4 of the prior
year** (roughly Oct–Dec), and half-day times can trail the calendar by weeks.

## Americas

| Market | Official source | 2027 status |
|---|---|---|
| NYSE (`nyse`) | [nyse.com/markets/hours-calendars](https://www.nyse.com/markets/hours-calendars) — corroborated by ICE's press release "NYSE Group Announces 2026, 2027 and 2028 Holiday and Early Closings Calendar" | **Published.** In `holidays.json`; re-checked 2026-12-18, unchanged. No Christmas Eve early close in 2027 (Dec 24 is the observed Christmas closure). (US Nasdaq follows the same calendar but has no market entry in this app.) |
| TSX (`tsx`) | [tsx.com/en/trading/calendars-and-trading-hours/calendar](https://www.tsx.com/en/trading/calendars-and-trading-hours/calendar) (note: `/holiday-schedule` path 404s — use `/calendar`). Cross-check: TMX's yearly "Settlement Schedule for … Holidays" PDF (2026: [tsx.com/en/resource/3407](https://www.tsx.com/en/resource/3407/)), which separates "Stock Market Holiday" (closed) from "Banking Holiday" (open, no settlement). | **Published** (found 2026-12-18). In `holidays.json`. The page also lists US holidays (MLK, Memorial Day, Juneteenth, etc.) — those only affect settlement of USD-denominated issues and are **not** closures. **TSX trades on the National Day for Truth and Reconciliation (Sep 30) and on Remembrance Day (Nov 11)** — banking holidays only. Christmas Eve closes early at 13:00. |

## Europe

| Market | Official source | 2027 status |
|---|---|---|
| LSE (`lse`) | [londonstockexchange.com/en/resources/markets-products/business-days](https://www.londonstockexchange.com/en/resources/markets-products/business-days) (the old `/equities-trading/business-days` path redirects here) | **Published.** JS-rendered, so it needs a real browser. The table runs through 2029. All ten 2027 entries are in `holidays.json`, including the two half days (Dec 24 and Dec 31, "closing process commences from 12:30 London time"). |
| Euronext Paris/Amsterdam/Brussels/Dublin (`euronext-paris`, `euronext-amsterdam`, `euronext-brussels`, `euronext-dublin`) | [euronext.com/en/trading/trading-hours-holidays](https://www.euronext.com/en/trading/trading-hours-holidays) plus the yearly holiday Info-Flash (2027: "ERRATUM – 2027 Holiday Calendar…", 2026-12-08, [euronext.com/en/media/16439/download](https://www.euronext.com/en/media/16439/download)). **Half-day times** are in a separate yearly "end of year – appendix to Euronext Instructions 4-01 4-03 Trading Manuals" xlsx (2026: [euronext.com/media/16687/download](https://www.euronext.com/media/16687/download)), linked from [live.euronext.com/en/resources/trading-hours-holidays](https://live.euronext.com/en/resources/trading-hours-holidays). | **Published**, half-day times pending for Paris/Amsterdam/Brussels. Their Dec 24/31 2027 half days carry **14:00** (the closing-auction uncross) over from the 2026 appendix, and their badge reads "Partially Updated" until the 2027 appendix confirms it. Dublin is confirmed: the circular's "close at 13:35 CET" is the end of trading-at-last, same as 2026, whose closing auction was 12:30 Dublin time — the convention `holidays.json` uses. Dublin trades on St Patrick's Day and the June/August/October bank holidays. |
| Oslo Børs (`oslo-bors`) | Same Euronext circular as above (Oslo joined Euronext); 2026's half-day schedule: [euronext.com/media/14571/download](https://www.euronext.com/media/14571/download) | **Published.** In `holidays.json`. Holy Wednesday (2027-03-24) is a half day: the circular gives the 13:10 final close; `holidays.json` uses 13:00, the end of continuous trading, as in 2026. A dedicated "Oslo – 2027 Half-Day Trading" appendix is still to come. |
| Deutsche Börse / XETRA (`xetra`) | [cashmarket.deutsche-boerse.com/cash-en/trading/trading-calendar-and-trading-hours](https://www.cashmarket.deutsche-boerse.com/cash-en/trading/trading-calendar-and-trading-hours) | **Published** (table runs 2026–2032). In `holidays.json`. The **last trading day of the year (Dec 30) has shortened hours**, announced each autumn in a "Final trading session" notice linked from that page: in 2026 the closing auction call started at 14:00, recorded as a 14:00 early close (the regular 17:30 close is also the start of the closing auction call). The page says the same "may apply" on 2027-12-30 — add it once the 2027 notice is out. |
| SIX Swiss Exchange (`six`) | Landing page: [six-group.com/.../trading-currency-holiday-calendar.html](https://www.six-group.com/en/market-data/news-tools/trading-currency-holiday-calendar.html); PDF: `https://www.six-group.com/dam/download/the-swiss-stock-exchange/trading/trading-provisions/regulation/trading-guides/trading-calendar-2027.pdf` | **Published** — the landing page may only link the current year's PDF; the next year's exists at the predictable URL (swap the year). In `holidays.json`. |
| Bolsa de Madrid / BME (`bme`) | [bolsasymercados.es/en/bme-exchange/trading/trading-calendar.html](https://www.bolsasymercados.es/en/bme-exchange/trading/trading-calendar.html) (still on the BME domain, not migrated to six-group.com) | **Published** (found 2026-12-18). In `holidays.json`. "On 24 and 31 December the BME markets will trade until 14:00 hrs CET." |
| Borsa Italiana (`borsa-italiana`) | [borsaitaliana.it/borsaitaliana/calendario-e-orari-di-negoziazione/calendario-borsa-orari-di-negoziazione.en.htm](https://www.borsaitaliana.it/borsaitaliana/calendario-e-orari-di-negoziazione/calendario-borsa-orari-di-negoziazione.en.htm). 2027 PDF: `.../calendario-e-orari-di-negoziazione/tradingcalendar2027.en.pdf` — **no hyphen**, unlike 2026's `tradingcalendar-2026.en.pdf`; take the link from the landing page rather than guessing. | **Published**, half-day time pending. **Dec 24 and Dec 31 2027 are half days** ("Half Trading Day, No TAH"), a change from 2026, when both were full closures. No official closing time yet, so they're **left out** of `holidays.json` and the badge reads "Partially Updated"; the three full closures are in. |
| Wiener Börse (`wiener-borse`) | [wienerborse.at/en/trading/trading-information/trading-calendar](https://www.wienerborse.at/en/trading/trading-information/trading-calendar/), which links a yearly PDF `uploads/u/cms/files/trading/stock-exchange-holidays-YYYY-en.pdf` | **Published.** All six 2027 closures are in `holidays.json`. The PDF also lists public holidays that are still trading days (Jan 6, Ascension, Whit Monday, Corpus Christi, Nov 1, Dec 8) — not closures. |
| Warsaw Stock Exchange / GPW (`gpw`) | Management Board resolutions, linked from [gpw.pl/komunikaty-i-uchwaly-gpw](https://www.gpw.pl/komunikaty-i-uchwaly-gpw) — 2027 calendar is Resolution No. 754/2025 (`gpw.pl/pub/GPW/uchwaly/2025/754_2025.pdf`); the live "Dni bez sesji" list on gpw.pl/szczegoly-sesji is a quick cross-check | **Published.** In `holidays.json`. |
| Nasdaq Stockholm/Copenhagen/Helsinki (`nasdaq-nordic-stockholm`, `nasdaq-nordic-copenhagen`, `nasdaq-nordic-helsinki`) | [nasdaq.com/european-market-activity/trading-hours](https://www.nasdaq.com/european-market-activity/trading-hours) — use the Equity column of the "Exchange Holiday Schedule YYYY" tables. Blocks fetch tools at the WAF but loads in a real browser. The equity derivatives PDF is "Nordic Equity Derivatives Trading Calendar 2026–2028". | **Published.** All three 2027 lists are in `holidays.json`. The page gives dates only, so holiday names in the file are ours. **Stockholm has 13:00 half days** (eves of Epiphany, Ascension and All Saints', Maundy Thursday, Walpurgis Eve); Copenhagen and Helsinki list none. |

## Asia-Pacific

| Market | Official source | 2027 status |
|---|---|---|
| TWSE (`twse`) | [twse.com.tw/en/trading/holiday.html](https://www.twse.com.tw/en/trading/holiday.html), backed by `twse.com.tw/rwd/en/holidaySchedule/holidaySchedule?response=json&date=YYYYMMDD` | **Published** (found 2026-12-18). In `holidays.json`. Query the API with **`date=YYYYMMDD`** (`year`, `queryYear` and `yy` are ignored and silently return the current year) and check `queryYear`. Its `total` counts a few rows that are *trading* days (first/last trading day around Lunar New Year) — the Chinese endpoint (`/rwd/zh/...`) labels them; don't add those. The two "no trading, clearing & settlement only" days before Lunar New Year are closures. |
| KRX (`krx`) | [global.krx.co.kr/contents/GLB/05/0501/0501110000/GLB0501110000.jsp](https://global.krx.co.kr/contents/GLB/05/0501/0501110000/GLB0501110000.jsp) | **Published.** The page needs a real browser: the year is submitted through a JS handler, not a URL parameter. All 16 dates are in `holidays.json`. KRX labels weekend-shifted days only as "Substitution Holiday"; `holidays.json` names each after the holiday it defers. |
| Tokyo Stock Exchange / JPX (`tse`) | [jpx.co.jp/english/corporate/about-jpx/calendar/index.html](https://www.jpx.co.jp/english/corporate/about-jpx/calendar/index.html) (blocks plain HTTP fetch with 403, but loads directly in the built-in browser) | **Published.** 2027 matches `holidays.json`, including the weekend entries the source also lists. |
| Hong Kong Exchange (`hkex`) | Circulars under `hkex.com.hk/-/media/HKEX-Market/Services/Circulars-and-Notices/Participant-and-Members-Circulars/SEHK/<year>/` (2027 schedule: circular **CT/077/26**, `.../SEHK/2026/ce_SEHK_CT_077_2026.pdf`; year-end half days restated in CT/191/26, 2026-12-01) | **Published.** Thirteen weekday closures plus three half days, all in `holidays.json`. Cross-checked against the gazette at [gov.hk/en/about/abouthk/holiday/2027.htm](https://www.gov.hk/en/about/abouthk/holiday/2027.htm). 2027-12-27 is the "first weekday after Christmas Day," a general holiday in its own right; circulars state half days as "no afternoon session", so the `12:00` comes from HKEX's morning-only session. |
| SGX (`sgx`) | [sgx.com/stock-exchange/trading](https://www.sgx.com/stock-exchange/trading) → "Trading Hours & Opening/Closing Routine" → "Trading Schedules" (JS-rendered accordions; old `/securities/...` paths redirect to `/stock-exchange/...`). Closures follow the Ministry of Manpower calendar, which SGX names as its source: [mom.gov.sg/employment-practices/public-holidays](https://www.mom.gov.sg/employment-practices/public-holidays). Don't confuse it with `annual-market-exercise-calendar-v2`, the business-continuity exercise calendar. | **Published.** Eight closures (from MOM) plus three half days (Lunar New Year Eve, Dec 24, Dec 31) are in `holidays.json`. Half days end trading at 12:00, followed by a closing routine to 12:16 — `holidays.json` uses 12:00, matching the 17:00 (not 17:16) regular close. |
| ASX (`asx`) | Cash equities: [asx.com.au/markets/market-resources/trading-hours-calendar/cash-market-trading-hours/trading-calendar](https://www.asx.com.au/markets/market-resources/trading-hours-calendar/cash-market-trading-hours/trading-calendar) (WebFetch works) | **Published.** All 2027 dates are in `holidays.json`. Half days: "Normal trading ceases at 14:10 (Sydney time)". ANZAC Day has no weekday substitute in either 2026 or 2027 (2027-04-26 is marked **open**). The separate ASX 24 futures calendar is not relevant to this app. |
| NZX (`nzx`) | Yearly "NZX Market Holidays" memo, early December (2027: [nzx.com/announcements/484808](https://www.nzx.com/announcements/484808), "NZX Market Holidays – 2026/2028", 2026-12-01). The schedule is a PDF attachment: plain navigation **downloads** it and WebFetch gets 403, but an in-page `fetch()` from the announcement page can read it into memory; some names are glyph-encoded and need the PDF's ToUnicode map. | **Published.** All 13 2027 entries are in `holidays.json`. The memo marks Dec 24/31 as "Abbreviated Trading" without a time, and the trading-hours page it links (`nzx.com/investing/nzx-trading-hours`) still 404s. **13:30** is used, per NZX notices in 2018, 2024 and 2026 (2026's was a registry-office notice on NZX's platform, announcement 484967) — not yet stated for 2027. |

## Notes

- "Not yet published" doesn't mean the date doesn't exist anywhere — third-party
  aggregator sites (calendarlabs.com, mrtopstep.com, etc.) sometimes list
  provisional dates ahead of the official source. Those are deliberately
  excluded from `holidays.json`; only add dates once the exchange's own site
  confirms them. (SGX's closures are the one deliberate exception, and only
  because SGX itself names the government calendar as its source.)
- A half-day closing time carried over from the previous year (Euronext) is
  flagged with a "Partially Updated" badge, not "Fully Updated", until the
  exchange publishes it. A half day with no precedent time at all (Borsa
  Italiana 2027) is left out rather than guessed.
- JS-rendered or WAF-protected official sites (LSE, Nasdaq Nordic, KRX, SGX)
  resisted plain HTTP fetch tools — if re-checking these, use a real browser
  rather than a fetch/curl-style tool. Treat "fetch failed" as unknown rather
  than as "not published."
- **Don't navigate a browser straight to a PDF link** — on several exchanges
  (NZX, and potentially others) that triggers a file download / Save As dialog.
  WebFetch saves PDFs (and Euronext's xlsx appendices) to a local copy that can
  be read from disk; that worked for SIX, Wiener Börse, GPW, TMX, Borsa
  Italiana and Euronext.
- Re-read the **current** year's official table on every pass, not only whether
  next year has shipped: the 2026-08-17 and 2026-10-26 sweeps both found 2026
  closures or times the file had wrong or missing (KRX, TSX, Borsa Italiana,
  ASX, Nasdaq Stockholm, NZX), and the 2026-12-18 sweep found XETRA's shortened
  Dec 30 session.
