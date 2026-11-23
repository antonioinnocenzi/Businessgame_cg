# FY2025 size metrics: ABN AMRO, Bankinter, Credem (EUR m, consolidated, year to 31/12/2025)

Method notes: Prices = Yahoo chart API (query1.finance.yahoo.com/v8/finance/chart/<T>?period1=1751328000&period2=1759276800&interval=1d), raw `quote.close` (not adjclose; adjclose differs from close, so raw was used on purpose), 1 Jul - 30 Sep 2025, downloaded 23/11/2026. Av. mkt cap = arithmetic mean of daily closes x shares in force. ESEF = audited consolidated annual report in iXBRL on filings.xbrl.org (no page numbers; tagged facts and notes listed instead).

## 1. ABN AMRO Bank (ABN.AS)

### Takeaway
Revenues (NII + net fees) = 8,467; total operating income 8,716. Avg Q3-25 mkt cap about 21.0bn (issued) / 20.8bn (ex-treasury approx.). Employees 23,126 internal FTE (24,632 headcount).

### Cited Findings
- NII 6,335 (2024: 6,504); net fee and commission income 2,132 (2024: 1,910); sum 8,467; Operating income (total income, includes other operating income 249) 8,716 (2024: 8,861). Consolidated income statement, PDF p.295 (PDF page index; also management table p.40, note p.309) — [ABN AMRO Annual Report 2025 PDF](https://downloads.ctfassets.net/1u811bvgvthc/688tP3vcLbHAgEsUavbdMR/22bd74bf45996df3f6e76b0893ecc950/ABN_AMRO_Bank_-_Annual_Report_2025.pdf)
- Cross-check: Q4 2025 press release, full-year NII 6,335 and operating income 8,716 (table text garbled in extraction, headline figures consistent) — [Press release 11/02/2026](https://ml-eu.globenewswire.com/Resource/Download/05109134-8e72-4937-bc25-35ec5ae30059)
- Employees at 31/12/2025: 23,126 internal FTE (2024: 21,976), PDF p.47 and p.24; headcount (employees, ESRS S1) 24,632, of which NL 20,300, PDF p.258 — same Annual Report PDF
- Shares: issued 823,201,264 at 31/12/2025 vs 833,048,566 at 31/12/2024; the EUR 250m buyback (announced 6 Aug 2025, completed in Q3 2025, 9,847,302 shares purchased at avg EUR 25.39) was cancelled in Q4 2025; PDF p.370 (Note 33 Equity), also p.121 and p.399 — same PDF
- Mean raw close Q3-25 = EUR 25.2386 over 66 trading days (1 Jul 23.23 ... 30 Sep 27.25) — Yahoo API as above

### Inferences
- Shares in force during Q3 = 833,048,566 (cancellation only in Q4). Avg mkt cap issued = 25.2386 x 833.049m = 21,025. Treasury was building from 6 Aug to end Sep (total 9.85m by 30/09, day-by-day not published in what I read), so ex-treasury approximated with 823,201,264 for the whole quarter = 20,776 (lower bound; true avg between 20,776 and 21,025).
- 30/09/2025: close 27.25; issued 22,701; ex-treasury (823.2m) 22,432.
- Market cap is based on depositary receipts (DRs) price vs ordinary shares; 1 DR = 1 share.

### Gaps
- Daily treasury balance in Q3 (only total purchased known).

Reliability: revenues High; employees High (FTE and headcount both audited-report figures); mkt cap High on price, Medium on ex-treasury.
One-offs: none identified in the lines used; restructuring/right-sizing (-1,500 FTE in 2025) sits in personnel costs, not quantified here.

## 2. Bankinter (BKT.MC)

### Takeaway
NII 2,237.1 + net fees 795.1 = 3,032.1; gross income (margen bruto) 3,046.9. Avg Q3-25 mkt cap about 11.19bn (shares 898,866,154 unchanged in 2025). Employees 6,678 (year-end, headcount by category/sex).

### Cited Findings
- NII (InterestRevenueExpense) 2,237.092 (2024: 2,278.408); fee and commission income 996.380 less expense 201.327 = net 795.053 (2024: 917.332 - 200.265 = 717.067); gross income (GrossProfit tag, Margen bruto) 3,046.869 (2024: 2,901.478) — [Bankinter consolidated ESEF 2025 (published 24/02/2026), xhtml](https://filings.xbrl.org/VWMYAEQSTOPNV0SUGU82/2025-12-31/ESEF/ES/0/VWMYAEQSTOPNV0SUGU82-2025-12-31-1-es/reports/VWMYAEQSTOPNV0SUGU82-2025-12-31-1-es.xhtml) (facts JSON: https://filings.xbrl.org/VWMYAEQSTOPNV0SUGU82/2025-12-31/ESEF/ES/0/VWMYAEQSTOPNV0SUGU82-2025-12-31-1-es.json). Line items = consolidated income statement; note on fees "Comisiones percibidas y pagadas".
- Cross-check with company: NII 2,237, net fees 795, gross income 3,047, profit 1,090 — [Bankinter press release FY2025](https://www.bankinter.com/webcorporativa/sala-de-comunicacion/noticias/institucional/bankinter-obtiene-un-beneficio-record-de-1090-millones-de-euros-en-2025-un-14-4-mas-impulsado-por-el-crecimiento-del-negocio-con-clientes) (read via search snippet only; site blocks automated fetch with Cloudflare)
- Shares: 898,866,154 at 31/12/2023, 31/12/2024 and 31/12/2025, "no movements in 2025", nominal EUR 0.30, share capital EUR 269,660k (note Capital social) — same ESEF
- Treasury shares: average 199 thousand shares in 2025 (EPS note); balance EUR 2.285m (31/12/2025) — negligible (about 0.02%) — same ESEF
- Employees 31/12/2025: by category/sex total 3,324 men + 3,354 women = 6,678 (note Personal); country table (labelled "full-time") also 6,678: Spain 5,405, Lux 42, Portugal 888, Ireland 343. Average employees 2025: 6,659 (3,319+3,340) — same ESEF
- Mean raw close Q3-25 = EUR 12.4539, 66 trading days (1 Jul 11.05 ... 30 Sep 13.405) — Yahoo API

### Inferences
- Avg mkt cap issued = 12.4539 x 898.866m = 11,194; ex-treasury (-0.2m sh) = 11,192 (immaterial). 30/09/2025: 13.405 x 898.866 = 12,049.
- Net fees 795 is reported net of agent-network/partner fees already (per company), so equals fee income less expense in the audited statements.

### Gaps
- Pages: ESEF has no page numbers; PDF of consolidated accounts not retrievable (bankinter.com behind Cloudflare). Individual-accounts PDF on bankinter.pt is the parent-only report, not used.

Reliability: revenues High; mkt cap High; employees High (6,678 headcount; "FTE" label in country table is the same number, so treat as headcount, Medium on label).
One-offs: none material identified in the lines used; 2025 gross income includes other operating expense 130 (2024: 215).

## 3. Credem (CE.MI), Credito Emiliano group

### Takeaway
Audited statement: NII (item 30) 1,101.0 + net fees (item 60) 640.3 = 1,741.3; gross income (item 120 Margine di intermediazione) 1,939.5. Credem's own reclassified view: financial margin 973.9 + service margin 909.6 = 1,883.5 (different definition). Avg Q3-25 mkt cap about 4.53bn; employees: year-end figure NOT FOUND in primary source (average 6,629; secondary 6,731 unverified).

### Cited Findings
- Consolidated income statement 2025 (EUR k): interest income 1,664,315; interest expense (563,308); item 30 margin of interest 1,101,007 (2024: 1,220,857); fees income 858,293; fee expense (217,995); item 60 net fees 640,298 (2024: 658,655); item 120 Margine di intermediazione 1,939,519 (2024: 2,071,963). Source: [Credem consolidated ESEF 2025 (filed 17/04/2026 version 1), xhtml](https://filings.xbrl.org/8156004B244AA70DE787/2025-12-31/ESEF/IT/1/8156004B244AA70DE787-2025-12-31-0-it/reports/8156004B244AA70DE787-2025-12-31-0-it.xhtml) (JSON: https://filings.xbrl.org/8156004B244AA70DE787/2025-12-31/ESEF/IT/1/8156004B244AA70DE787-2025-12-31-0-it.json)
- Same figures in the FY2025 results press release (5 Feb 2026), consolidated income statement table (about p.12 of release; copy hosted at [windpress PDF](https://windpress.fra1.cdn.digitaloceanspaces.com/554645/103_163016_2026_oneinfo.pdf); official credem.it file not retrievable). Release management view: net banking income 1,883.5 (2024: 2,032.3), financial margin 973.9 (1,119.5), service margin 909.6 (912.8), staff costs 620.9.
- Shares: ordinary shares 341,320,065 at start and end of 2025 (no new issues/cancellations; only treasury purchases of 1,500,000 and 516,113 free shares to staff); treasury 1,677,462 at 31/12/2025 (693,575 at 31/12/2024); in circulation 339,642,603 at 31/12/2025 — Note 13.2 of same ESEF; also [CONSOB share capital page](https://www.consob.it/web/consob-and-its-activities/w/credito-emiliano-spa-capitale-sociale-2) (341,320,065)
- Treasury during Q3: 1,522,868 shares (0.44%) after purchases of 4-8 Aug 2025 (per press notice 11 Aug 2025, seen via search snippet only: https://www.wallstreetitalia.com/?p=788767); 409,631 in mid-June 2025 — snippet only
- Employees: "Numero medio dei dipendenti" total 6,629 for 2025 (6,598 for 2024), of which employees 6,591 (executives 175, managers 3,151, other 3,265) plus other staff 38; part-timers counted at 50% (average, FTE-like) — Note 12.2 of same ESEF (column headers garbled; 2025 column read as first)
- Secondary only: 6,731 employees (from 6,614) reported by search summary of Il Sole 24 Ore page; could not be confirmed in page text — treat as unverified
- Mean raw close Q3-25 = EUR 13.2665 over 65 trading days (Borsa Italiana closed 15 Aug 2025 per Yahoo; ABN/BKT show 66) (1 Jul 12.32 ... 30 Sep 13.70; Sep max 14.00) — Yahoo API

### Inferences
- Avg mkt cap issued = 13.2665 x 341.320m = 4,528; ex-treasury approx (using 1,522,868 treasury, Aug level, constant) = 4,508 (treasury moved in the quarter, so approximate). 30/09: 13.70 x 341.320 = 4,676 (ex-treasury about 4,655).
- Use item 30 + item 60 (1,741.3) for consistency with ABN/Bankinter; Credem's "margine finanziario" 973.9 excludes dividends/other lines and nets Credemvita and reclassifications, so not comparable.

### Gaps
- Year-end 31/12/2025 headcount: NOT FOUND (annual report PDF on credem.it not reachable by tooling; only ESEF notes read).
- Exact treasury balance at 30/09/2025: NOT FOUND.

Reliability: revenues High (audited ESEF); mkt cap High on price, Medium on ex-treasury; employees Low (average only / unverified secondary).
One-off: net profit 621.5 includes EUR 98.6m gain on sale of merchant acquiring business (522.8 excluding) — sits in profit line below gross income used; item 120 is unaffected as far as verified.

## Items to check manually
1. Credem year-end headcount (Relazione finanziaria / DNF 2025 on credem.it; compare 6,731) and treasury shares at 30/09/2025 (Credem buyback notices Sep/Oct 2025).
2. Bankinter: confirm 6,678 headcount vs FTE on Memoria 2025 "Gestión de personas" (blocked to automation) and that PDF of consolidated accounts shows same income-statement lines.
3. ABN: ex-treasury daily share count Q3 2025 (buyback weekly reports) if ex-treasury average matters; confirm 24,632 headcount vs 23,126 FTE choice.
4. Credem Yahoo series has 65 days vs 66 for others (15 Aug closed) — fine, flag only.
5. ESEF figures have no page numbers; open the xhtml viewers if page references are required.
