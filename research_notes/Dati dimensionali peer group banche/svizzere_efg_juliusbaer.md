# FY2025 size metrics (revenues, market cap, employees) - EFG International (EFGN.SW) and Julius Baer (BAER.SW)

Scope: consolidated group, FY2025 (year ended 31/12/2025); market cap as of 30/09/2025. All documents accessed 2026-11-23. Reporting currency of both groups: CHF. Research only, no Excel file touched.
Conventions: "AR" = Annual Report 2025. Page numbers are PDF page = printed page (verified for EFG AR; for Julius Baer AR and both Sustainability Reports the PDF page was checked by rendering/extracting the page). Pages were read from the PDFs directly (pdftotext + rendered images of the key JB tables).

## 0. FX rates used (ECB euro foreign exchange reference rates, CHF per 1 EUR)

### Takeaway
Three ECB rates are needed: 2025 annual average 0.93703 (P&L items), 30/09/2025 0.9364 (market cap), 31/12/2025 0.9314 (spot reference). All pulled directly from the ECB Data Portal API (primary source).

### Cited Findings
- 2025 annual average EUR/CHF = 0.9370309803922 (ECB publishes this as ~0.9370); 2024 average was 0.95262578125 (series EXR.A.CHF.EUR.SP00.A) — [ECB API annual avg](https://data-api.ecb.europa.eu/service/data/EXR/A.CHF.EUR.SP00.A?startPeriod=2024&endPeriod=2025&format=csvdata)
- 30/09/2025 EUR/CHF = 0.9364 (29/09 = 0.9357; 01/10 = 0.9365) — [ECB API daily](https://data-api.ecb.europa.eu/service/data/EXR/D.CHF.EUR.SP00.A?startPeriod=2025-09-29&endPeriod=2025-10-01&format=csvdata); consistent with the NBS republication of the ECB rates [nbs.sk 2025-09-30](https://nbs.sk/export/en/exchange-rate/2025-09-30/pdf) (0.9364)
- 31/12/2025 EUR/CHF = 0.9314 (29/12 and 30/12 = 0.9293) — [ECB API daily](https://data-api.ecb.europa.eu/service/data/EXR/D.CHF.EUR.SP00.A?startPeriod=2025-12-29&endPeriod=2025-12-31&format=csvdata)
- Human-readable ECB page for the CHF series: [ECB Swiss franc reference rate page](https://www.ecb.europa.eu/stats/policy_and_exchange_rates/euro_reference_exchange_rates/html/eurofxref-graph-chf.en.html)
- Conversion rule: EUR = CHF / rate (rate is CHF per EUR).
- (Used only for the cross-check in section 2) ECB 26/09/2025: EUR/CHF 0.9332, EUR/USD 1.1672 — [ECB API](https://data-api.ecb.europa.eu/service/data/EXR/D.CHF+USD.EUR.SP00.A?startPeriod=2025-09-26&endPeriod=2025-09-26&format=csvdata)

### Inferences
- Using the average rate for P&L and the 30/09 rate for market cap follows the instruction; the 31/12 spot conversions below are for reference only (CHF slightly stronger at year-end, so spot EUR figures are ~0.6% higher than average-rate ones).

### Gaps
- None for FX.

---

## 1. REVENUES (FY2025)

### Takeaway
EFG: NII CHF 325.9m + net fees CHF 782.0m = CHF 1,107.9m (EUR 1,182.4m at avg rate); total Operating income (IFRS, reported) CHF 1,669.0m (EUR 1,781.2m). Julius Baer: NII CHF 124.6m + net commission and fee income CHF 2,314.3m = CHF 2,438.9m (EUR 2,602.8m); IFRS Operating income CHF 3,760.4m (EUR 4,013.1m), adjusted CHF 3,860.9m. Recommended column figure = NII + net fees (the analyst's literal formula), but note it captures only ~65-66% of each group's operating income because trading/FX/FVTPL/treasury-swap income is large for both.

### Cited Findings

#### 1A. EFG International - source documents
- Document: EFG International, "Annual Report 2025" (256 pages), published with FY2025 results on 18 Feb 2026 (per search coverage) — PDF: https://a.storyblok.com/f/272522/x/b7b18673fe/efg_annual_report_2025.pdf ; listed at EFG download centre [ar.efginternational.com/2025/download-center](https://ar.efginternational.com/2025/download-center). Accessed 2026-11-23.
- A standalone FY2025 results press release/presentation PDF was NOT found on the EFG AR download centre (it lists only Annual Report and Sustainability Report). Results date 18/02/2026 and headline numbers are confirmed by secondary coverage only, e.g. [Wealth Briefing](https://www.wealthbriefing.com/html/article.php/efg-says-ifrs-profit-rose-slightly-in-2025%3B-asset-inflows-strongest-since-gfc), [Quartr](https://quartr.com/events/efg-international-ag-efgn-h2-2025_FL9i9j7w); the AR itself is the primary source used.

#### 1B. EFG - IFRS consolidated income statement (CHF m, FY2025 vs FY2024)
Source: [EFG AR 2025](https://a.storyblok.com/f/272522/x/b7b18673fe/efg_annual_report_2025.pdf), "Consolidated income statement for the year ended 31 December 2025", p.120 (PDF text layout is scrambled; values mapped and checked by arithmetic: 325.9 + 782.0 + 561.1 = 1,669.0).
- Interest and discount income 1,168.6 (2024: 1,461.3); Interest expense (842.7) (1,078.0)
- **Net interest income 325.9** (2024: 383.3) - p.120; detail in Note 4, p.132 ("Net interest income 325.9"; total interest and discount income 1,168.6, total interest expense (842.7))
- Banking fee and commission income 955.0 (2024: 902.6); banking fee and commission expense (173.0) (2024: (235.6))
- **Net banking fee and commission income 782.0** (2024: 667.0) - p.120; detail in Note 5, p.133 (advisory and management fees 483.5, brokerage fees 288.9, other services 182.6 = fee income 955.0; fee expense (173.0))
- Net other income 561.1 (2024: 448.6): dividend income 2.3, FX income 405.8, fair value gains less losses on financial instruments 88.0, gains on investment securities disposal 1.4, other operating income 63.6 - p.120
- **Operating income ("Operating income" in the income statement; there is no line called "Total operating income") 1,669.0** (2024: 1,498.9) - p.120; also Key figures p.3 and Financial review p.30 ("operating income rose by 11% to a record CHF 1,669.0 million").
- Operating expenses 1,175.9; Operating profit 493.1; net profit 325.4 of which attributable to equity holders 325.2 (p.120; the Chair/CEO letter p.~30 quotes net profit 325.4 in one place, key figures 325.2)
- Basis: IFRS reported (audited consolidated financial statements; audit report on p.227). EFG does not present an "adjusted" operating income in the AR income statement; the AR narrative on p.30 quantifies one-offs (below).

#### 1C. EFG - computed revenue figures and EUR conversions (EUR m = CHF m / rate)
| Item (CHF m) | CHF m | EUR m @ avg 2025 0.93703 | EUR m @ spot 31/12/25 0.9314 |
|---|---|---|---|
| (a) Net interest income | 325.9 | 347.8 | 349.9 |
| (b) Net banking fee and commission income | 782.0 | 834.6 | 839.6 |
| (c) = (a)+(b) | 1,107.9 | 1,182.4 | 1,189.5 |
| (d) Operating income (IFRS) | 1,669.0 | 1,781.2 | 1,791.9 |
(c) is 66.4% of (d). Sum (c) is my computation from the two cited lines.

#### 1D. Julius Baer - source documents
- Document: "Annual Report 2025, Julius Baer Group Ltd." (252 pages; PDF metadata title "Annual Report 2025 Julius Baer Group Ltd.", created 13 Mar 2026). Julius Baer says the Annual Report 2025 and Sustainability Report 2025 were published on 16 March 2026 and are available at www.juliusbaer.com/reports (per [Julius Baer news item, via search result](https://www.juliusbaer.com/en/media/news-portal/julius-baer-publishes-annual-report-2025-and-sustainability-report-2025/); juliusbaer.com returned HTTP 403 to my fetch tools so I could not retrieve the official PDF URL).
- PDF actually read: copy hosted by the Hong Kong Monetary Authority repository: https://vpr.hkma.gov.hk/statics/assets/doc/100301/ar_25/ar_25_eng.pdf (content = Julius Baer Group's own report; title page and contents match). Accessed 2026-11-23. Analyst should replace with the juliusbaer.com/reports link when verifying; a direct juliusbaer.com/fileadmin URL for the Group AR was NOT found.
- The FY2025 results media release/presentation: page [Presentation of the 2025 full year results](https://www.juliusbaer.com/it/media/news-portal/presentation-of-the-2025-full-year-results-for-the-julius-baer-group/) exists (not fetchable, 403); headline numbers cross-checked with a [Yahoo Finance news article](https://finance.yahoo.com/news/julius-baer-profit-slumps-2025-130231652.html) and [finews.asia](https://www.finews.asia/finance/44631-julius-baer-stefan-bollinger-financial-results-2025).

#### 1E. Julius Baer - IFRS consolidated income statement (CHF m)
Source: [JB AR 2025 mirror](https://vpr.hkma.gov.hk/statics/assets/doc/100301/ar_25/ar_25_eng.pdf), "Primary financial statements - Consolidated income statement", p.130 (verified on rendered image).
- Interest income on financial instruments measured at amortised cost or FVOCI 1,827.9 (2024: 2,508.9); interest expense 1,703.3 (2,131.6)
- **Net interest income 124.6** (2024: 377.3)
- Commission and fee income 2,624.3 (2,456.9); Commission expense 310.0 (252.7)
- **Net commission and fee income 2,314.3** (2024: 2,204.3)
- Net income from financial instruments measured at FVTPL 1,608.1 (1,282.1)
- Net credit losses/(recoveries) on financial instruments 212.5 (14.8) - deducted INSIDE operating income
- Other ordinary results -74.1 (12.0)
- **Operating income (IFRS) 3,760.4** (2024: 3,860.9) - p.130; Financial performance text p.11 ("IFRS operating income declined by 3% to CHF 3,760 million")
- Profit before taxes 937.6; Net profit 763.8 (p.130)

#### 1F. Julius Baer - adjusted (APM) figures
Source: JB AR 2025 p.10 "Adjusted consolidated income statement" and Key figures p.5 (verified on rendered images). JB's "adjusted" basis excludes only M&A-related items.
- Adjusted NII 124.9 (2024: 377.3); net commission and fee income 2,314.3; FVTPL 1,608.1; net credit losses 212.5; adjusted other ordinary results 26.2 (IFRS: -74.1)
- **Adjusted operating income 3,860.9** (2024: 3,860.9) - p.5 and p.10. Difference vs IFRS ~100 = mainly the one-off non-cash Brazil sale effect (cumulative currency translation adjustments recycled to P&L), JB AR p.11.
- Underlying operating income (adjusted, excluding the 212.5 net credit losses) = 3,860.9 + 212.5 = 4,073.4 (+6% y/y) - consistent with p.9/11 text and secondary coverage; this is my computation.
- Operating income before credit losses, IFRS = 3,760.4 + 212.5 = 3,972.9 (my computation; most comparable to Italian "margine di intermediazione", which is pre-impairment, and to EFG's Operating income, where EFG's loss-allowance expense of CHF 10.7m sits below the operating profit line).

#### 1G. Julius Baer - computed revenue figures and EUR conversions
| Item (CHF m) | CHF m | EUR m @ avg 0.93703 | EUR m @ spot 0.9314 |
|---|---|---|---|
| (a) Net interest income (IFRS) | 124.6 | 133.0 | 133.8 |
| (b) Net commission and fee income | 2,314.3 | 2,469.8 | 2,484.8 |
| (c) = (a)+(b) | 2,438.9 | 2,602.8 | 2,618.5 |
| (c') adjusted NII 124.9 + (b) | 2,439.2 | 2,603.1 | 2,618.9 |
| (d) Operating income IFRS reported | 3,760.4 | 4,013.1 | 4,037.4 |
| (d') Operating income adjusted | 3,860.9 | 4,120.4 | 4,145.3 |
| (d'') IFRS op. income before credit losses | 3,972.9 | 4,239.9 | 4,265.5 |
| (d''') Underlying (adj., ex net credit losses) | 4,073.4 | 4,347.1 | 4,373.4 |
(c) is 64.9% of (d).

#### 1H. Comparability notes
- Both are classified (per the analyst brief) as GICS "Capital Markets" (pure wealth managers) rather than Banks. I did not independently verify the GICS classification from a source. Implication: "margine di intermediazione" (Italian bank concept: interest margin + net fees + dividends + trading/FV/hedging results + disposal gains) is only partially captured by NII + net fees. For JB, FVTPL income of CHF 1,608.1m (which includes treasury swap income that is economically interest income, see p.12) exceeds NII by 13x; JB itself notes interest-driven revenue "shifted further towards net income from financial instruments measured at FVTPL" (p.11). EFG similarly: treasury swap income and FX income of CHF 405.8m sit in "net other income" (p.30 text, p.120). So NII alone understates "interest-like" income at both.
- EFG one-offs affecting operating income: gain from insurance recovery (settlement of an insurance claim for past legal fees/provisions) booked in Other profits: CHF 54.5m in 2025 (CHF 12.5m in 2024) per Review p.30 and Note 9/Other operating income p.135; the Chair/CEO letter (p.7) quotes the same item as CHF 45.4m ("net profit includes a provision for a previously disclosed legacy matter of CHF 59.5m, as well as a gain of CHF 45.4m from insurance recovery") - internal AR inconsistency (54.5 vs 45.4) that I could not reconcile; possibly different (net/gross) bases, not explained in the text read. Revenue margin ex-insurance recovery 95bp vs 98bp (p.30). Legacy life insurance portfolio: sale of ~22% of directly held policies in H1 2025; income from the portfolio was negative in H2 2025 (p.30).
- EFG M&A: Cité Gestion (Geneva private bank, 100%) completion announced 6 Oct 2025, i.e. AFTER 30/09/2025 - consideration CHF 134.6m (cash 54.2m, 2,768,036 EFGI treasury shares worth 46.2m, contingent cash 34.2m); contributed revenues CHF 19.6m and net profit CHF 1.2m for 6 Oct - 31 Dec 2025 (about 12 weeks); pro forma full-year ~CHF 47.1m revenue (Note 57, pp.222-223). Investment Services Group (ISG, New Zealand), 75% acquired 31 Jul 2025, CHF 32.6m; revenues CHF 5.4m from 1 Aug (Note 57, p.222). Hence FY2025 revenue includes only partial-year contributions; the 31/12/2025 headcount/AuM include both.
- JB one-offs: sale and deconsolidation of Julius Baer Brazil (domestic Brazilian business, completed March 2025; AuM CHF 8bn, -250 FTEs, 28 RMs) - IFRS other ordinary results include a one-off non-cash impact (cumulative currency translation adjustments recycled; "CHF 99m net impact" on net profit) (AR p.9, p.11, p.12). Net credit losses of CHF 212.5m in 2025 (vs 14.8m in 2024) after the credit review completed Nov 2025, reducing IFRS operating income (AR p.5, p.9, p.10). I searched the extracted text of the whole JB AR 2025 for "Signa" and found no mention (only unrelated words such as "signature"); the 2025 credit losses are attributed in the AR to the mortgage book and remaining private-debt loan book, partly offset by recoveries on legacy 2023 cases (p.5 footnote 2). So no Signa-specific figure can be cited from the FY2025 AR.
- Restatements: no restatement of the 2024 income statement figures found for either group in the lines cited (JB 2024 operating income 3,860.9 equals both IFRS and adjusted). EFG AR p.151 notes restated comparative on a note presentation only (investment securities table) - not income statement.

#### 1I. Reliability ratings (revenues)
- EFG NII, net fees, Operating income: High - audited IFRS consolidated income statement in the company's own FY2025 AR (p.120, 132-133); arithmetic cross-check passes; headline 1,669.0 also in secondary coverage.
- JB NII, net commission, Operating income (IFRS and adjusted): High - audited IFRS statement p.130 and APM tables p.5/p.10 in the Group's AR (copy hosted on HKMA site, not on juliusbaer.com; copy verified by title/metadata; confirm against official link).
- EUR conversions: High (ECB primary rates); the sum (c) is a derived figure (High as long as the definition is accepted).

### Inferences
- Recommended figure for the column: the analyst's literal definition, NII + net fees: EFG CHF 1,107.9m = EUR 1,182.4m; JB CHF 2,438.9m = EUR 2,602.8m (average ECB rate, IFRS reported). Reason: it follows the stated instruction and is fully traceable to two audited lines in each report. Caveat: it excludes trading/FVTPL/FX/treasury income (34-35% of operating income), so for these two firms it is not a like-for-like substitute for a bank's "margine di intermediazione"; recommend adding a note/comment, and, if the table permits one alternative, use IFRS "Operating income" (EFG EUR 1,781.2m; JB EUR 4,013.1m, or JB EUR 4,239.9m before credit losses to be like-for-like with EFG).
- Do not use JB adjusted operating income (3,860.9) as primary: the adjustment only removes the one-off Brazil/M&A effects, but the CHF 212.5m credit-loss deduction is retained in both IFRS and adjusted operating income, so JB operating income is not gross of impairments while EFG's is.
- EFG's 2025 operating income benefits from a ~CHF 54.5m insurance gain (3% of operating income) that is non-recurring.

### Gaps
- No standalone EFG FY2025 results press release/presentation PDF located (only AR). No juliusbaer.com direct PDF URL located (site returns 403 to automated fetch); the HKMA-hosted copy was used.
- The EFG insurance recovery gain is CHF 54.5m in the Financial review/notes but CHF 45.4m in the Chair/CEO letter - unresolved.
- GICS classification not independently verified in this research.

---

## 2. MARKET CAPITALISATION at 30/09/2025 (Q3 2025)

### Takeaway
Reconstructed (closing price x shares outstanding net of treasury, ECB 0.9364): EFG about CHF 4,826m = EUR 5,154m; Julius Baer about CHF 11,267m = EUR 12,032m. Prices come from Yahoo Finance (raw close, CHF): EFGN 16.18, BAER 54.96. Share counts are 31/12/2025 values (the 30/09/2025 treasury-share count is not disclosed in the sources found), so a small error (below ~3% for EFG, ~0.5% for JB) is possible.

### Cited Findings

#### 2A. Closing prices on 30/09/2025 (SIX Swiss Exchange, CHF)
- EFGN.SW close 16.18 (29/09 = 16.00; 01/10 = 16.36); adjusted close 15.589 (dividend-adjusted, NOT used) — [Yahoo Finance chart API, EFGN.SW](https://query1.finance.yahoo.com/v8/finance/chart/EFGN.SW?period1=1759017600&period2=1759363200&interval=1d&events=div) (exchange EBS = SIX, currency CHF). Accessed 2026-11-23.
- BAER.SW close 54.96 (29/09 = 54.32; 01/10 = 55.04); adjusted close 52.666 (NOT used) — [Yahoo Finance chart API, BAER.SW](https://query1.finance.yahoo.com/v8/finance/chart/BAER.SW?period1=1759017600&period2=1759363200&interval=1d&events=div). Accessed 2026-11-23.
- Last trading day of Q3 2025 = Tuesday 30/09/2025 (both series have a bar on that date).

#### 2B. Share counts
EFG (source: [EFG AR 2025](https://a.storyblok.com/f/272522/x/b7b18673fe/efg_annual_report_2025.pdf)):
- Shares issued at 31/12/2025: 307,100,183 registered shares, nominal CHF 0.50 (Corporate governance pp.35 and 37; Note 36 p.182). 31/12/2024: 312,687,711; in 2025, 6,000,000 shares cancelled (repurchased Sept 2023-Sept 2024) and 412,472 issued for RSUs (p.37). The timing of the cancellation/issues within 2025 is not stated in the extract, so the issued count at 30/09/2025 is not confirmed to equal 307,100,183.
- Treasury shares at 31/12/2025: 8,844,832 (Note 36, p.182: movement table 2025: opening 13,306,183; repurchased 11,843,398; employee plans exercised 6,523,382; shares delivered for acquisitions 3,781,367; cancellation 6,000,000; closing 8,844,832 - arithmetic checked). Net shares outstanding at 31/12/2025 = 307,100,183 - 8,844,832 = 298,255,351 (my computation).
- 2,768,036 treasury shares were delivered to Cité Gestion sellers at the 6 Oct 2025 closing and 1,013,331 to ISG sellers on 31 Jul 2025 (Note 57, pp.222-223). So at 30/09/2025 the Cité Gestion shares were still in treasury (supporting a lower net outstanding count at 30/09 than at 31/12, other things equal, but buybacks in Q4 also change it).
- EFG's own market cap figures: Key figures p.3: "Shares outstanding, in millions 307.1", "Market capitalisation at 31 December CHF 5,685m (2024: 3,940m)"; Corporate governance p.35: "market capitalisation of total shares listed was CHF 5.85 billion on 31 December 2025". Check: last SIX close of 2025 was 30/12/2025 = CHF 19.06 ([Yahoo EFGN.SW](https://query1.finance.yahoo.com/v8/finance/chart/EFGN.SW?period1=1767052800&period2=1767312000&interval=1d)); 19.06 x 307,100,183 = 5,853m (matches "5.85 bn", total listed shares) and 19.06 x 298,255,351 = 5,685m (matches Key figures p.3, so EFG's key-figure market cap is net of treasury). The Sustainability Report ([EFG SR 2025](https://a.storyblok.com/f/272522/x/9942af3642/efg_sustainability_report_2025.pdf), p.9) says "CHF 1,745 million increase in total market capitalisation" (3,940 to 5,685), consistent.
- Weighted average shares 2025 (basic): 299,645 thousand (Note 14, p.140) - used only as a sensitivity.

Julius Baer (source: [JB AR 2025 mirror](https://vpr.hkma.gov.hk/statics/assets/doc/100301/ar_25/ar_25_eng.pdf)):
- Shares issued: 206,001,780 (unchanged at 31/12/2024 and 31/12/2025) (Key figures p.5; Note 14 p.161).
- Treasury shares held by Group entities: 1,006,012 at 31/12/2025 (31/12/2024: 1,143,688); Julius Baer Group Ltd itself held none (Note 14 p.161; Parent company notes). Shares outstanding at 31/12/2025 = 204,995,768 (Note 14, p.161). Weighted average shares outstanding 2025: 205,512,319 (p.5).
- JB's own Key figures p.5: market capitalisation CHF 12,855m at 31/12/2025 (2024: 12,084m). Check: 62.40 (SIX close 30/12/2025, [Yahoo BAER.SW](https://query1.finance.yahoo.com/v8/finance/chart/BAER.SW?period1=1767052800&period2=1767312000&interval=1d)) x 206,001,780 = 12,855m: JB's key-figure market cap is on ISSUED shares (treasury NOT excluded), whereas EFG's is net of treasury. Different conventions between the two companies' own reported figures.
- Shares outstanding at 30/09/2025 / treasury at 30/09/2025: not disclosed in the AR (no quarterly report); NOT FOUND.

#### 2C. Reconstructed market cap at 30/09/2025 (CHF m = price x shares; EUR m = CHF / 0.9364)
| Company | Basis | Price (CHF) | Shares | CHF m | EUR m |
|---|---|---|---|---|---|
| EFG | net of treasury (31/12/25 count) - RECOMMENDED | 16.18 | 298,255,351 | 4,825.8 | 5,153.5 |
| EFG | issued/listed shares (307,100,183) | 16.18 | 307,100,183 | 4,968.9 | 5,306.4 |
| EFG | weighted avg 2025 (299,645k) | 16.18 | 299,645,000 | 4,848.3 | 5,177.5 |
| Julius Baer | net of treasury (31/12/25 count) - RECOMMENDED | 54.96 | 204,995,768 | 11,266.6 | 12,031.8 |
| Julius Baer | issued shares (206,001,780) | 54.96 | 206,001,780 | 11,321.9 | 12,090.8 |
ECB rate 30/09/2025: 0.9364 ([ECB API](https://data-api.ecb.europa.eu/service/data/EXR/D.CHF.EUR.SP00.A?startPeriod=2025-09-29&endPeriod=2025-10-01&format=csvdata)).

#### 2D. Cross-checks and discrepancies
- companiesmarketcap.com (USD, weekly data points; no 30/09 point): EFG 27/09/2025 point = USD 5.913bn (value 59,134 on a scale where the current 23/11/2026 point 58,343 matches the page's "USD 5.83 billion"), 04/10 = USD 6.243bn; JB 27/09 point = USD 13.777bn, 04/10 = USD 14.206bn — [companiesmarketcap EFG](https://companiesmarketcap.com/efg-international/marketcap/), [companiesmarketcap Julius Baer](https://companiesmarketcap.com/julius-baer/marketcap/). The 27/09 (Saturday) point reflects Friday 26/09 close. Convert with ECB 26/09 rates (EUR/CHF 0.9332, EUR/USD 1.1672 => USD/CHF 0.7995): EFG implied CHF 4,728m vs my reconstruction at the 26/09 close (Yahoo 15.76 x 298.26m = CHF 4,700m): +0.6%; JB implied CHF 11,015m vs mine (53.66 x 204.996m = CHF 11,000m): +0.1%. So companiesmarketcap's share counts are close to net-of-treasury counts (EFG ~299.9m implied; JB ~205.3m implied), supporting the net-of-treasury choice. This validates the price level and share counts but is NOT a same-day check of the 30/09 close.
- Other price sources I tried: stockanalysis.com history pages only returned 2026 data via my tools (not usable); a search-tool summary of the stockanalysis EFGN table gave 2 Oct 2025 close 16.30 and 3 Oct 16.60 (unverified, consistent with Yahoo 30/09 = 16.18, 01/10 = 16.36). Google Finance snippet "BAER CHF 72.64 Oct 2" has no year and is a 2026 price level (stockanalysis shows 71-77 in Sept/Oct 2026); disregarded. Stooq blocked automated access (JS challenge). SIX Swiss Exchange and company IR share pages were not retrievable (JB IR pages return 403).
- Therefore the 30/09/2025 closing prices rest on one source (Yahoo Finance, which sources SIX data) plus an indirect consistency check; no discrepancy was found, but I could not obtain a second same-day price quote.
- Discrepancies to note: (i) EFG's reported 31/12 market cap differs by definition (CHF 5,685m net vs CHF 5.85bn total listed) - both in the same AR; (ii) JB reports market cap on issued shares, EFG on net outstanding; (iii) Yahoo "adjusted close" differs from raw close - raw close used.

#### 2E. Reliability ratings (market cap)
- Price at 30/09/2025: Medium-High - Yahoo Finance (exchange data via third-party aggregator), raw close; indirect agreement with companiesmarketcap; no same-day second source.
- Share counts: Medium - audited 31/12/2025 figures from AR, but used as proxy for 30/09/2025 (treasury positions and, for EFG, timing of the 6,000,000-share cancellation may differ).
- FX 30/09/2025: High (ECB).
- Resulting market cap: Medium (EFG slightly lower than JB because of share-count uncertainty: plausible range EUR 5.15-5.31bn for EFG; EUR 12.03-12.09bn for JB).

### Inferences
- Recommended figures for the table (EUR m): EFG 5,154 (CHF 4,826m); Julius Baer 12,032 (CHF 11,267m), both = 30/09/2025 close x net-of-treasury shares, ECB 0.9364. If the analyst's source convention is "total listed shares", use 5,306 and 12,091 instead; the difference is 3.0% for EFG and 0.5% for JB.
- EFG's net-of-treasury count at 30/09 may be somewhat lower than at 31/12 (the 2.77m Cité Gestion shares were delivered after 30/09, ~0.9%), and the 6.0m-share cancellation does not affect the net figure (cancelled shares were already treasury). Net figure is therefore reasonably robust (within about +/-1-2%), more so than the issued-share figure.

### Gaps
- Exact shares outstanding / treasury shares at 30/09/2025 not found for either company (no Q3 report; AR gives year-end only).
- No second same-day (30/09/2025) closing price source retrieved (SIX, IR pages, stockanalysis historic, Google Finance not accessible).

---

## 3. TOTAL EMPLOYEES at 31/12/2025

### Takeaway
EFG: 3,225 FTE (AR p.3, p.30); a headcount for the whole group is not given in the AR (the sustainability report gives 3,101 headcount but excluding two subsidiaries). Julius Baer: 7,390 FTE (AR p.5, p.12); total headcount (workforce excl. externals) 7,731, of which 7,476 regular staff (Sustainability Report p.56). Recommended: FTE for both (the only comparable, consistently labelled measure published in the ARs).

### Cited Findings
- EFG: "At end-2025, the number of employees was 3,225 (full-time equivalents), compared to 3,114 at end-2024" — [EFG AR 2025](https://a.storyblok.com/f/272522/x/b7b18673fe/efg_annual_report_2025.pdf), Financial review, p.30; Key figures p.3 ("Number of employees (full-time equivalents) 3,225 / 3,114"; CROs headcount 763 / 703); compensation report text (workforce "grew to 3,225 FTE ... up 4% since 2024"). Includes Cité Gestion and ISG staff (the AR cites personnel costs related to those acquisitions, p.30; 67 CROs joined via the acquisitions, Sustainability Report p.9).
- EFG headcount-type data: [EFG Sustainability Report 2025](https://a.storyblok.com/f/272522/x/9942af3642/efg_sustainability_report_2025.pdf), GRI 2-7, p.78: permanent employees 3,001 + temporary 100 = 3,101 headcount (full-time 2,894, part-time 207), but "excluding apprentices, interns, trainees, externals and permanent leavers, as well as Shaw and Partners Limited, Australia, and Investment Services Group (New Zealand)". The SR itself notes (p.9) that its FTE scope differs from the AR's 3,225 FTE. So 3,101 is not a group-total headcount and is not comparable to 3,225.
- Julius Baer: "At the end of 2025, the Group employed 7,390 full-time equivalents (FTEs), a decline of 205 from end-2024" (7,595), incl. +184 FTEs from internalising formerly external staff and -250 FTEs from Julius Baer Brazil; 1,262 FTE relationship managers (-118) — [JB AR 2025 mirror](https://vpr.hkma.gov.hk/statics/assets/doc/100301/ar_25/ar_25_eng.pdf), Management Report p.12 and Key figures p.5 ("Personnel (FTE) - Number of employees 7,390 / 7,595; Number of relationship managers 1,262 / 1,380").
- Julius Baer headcount: [Julius Baer Sustainability Report 2025](https://carbonaccountingfinancials.com/files/institutions_downloads/2026-03-16-JuliusBaer-FYR2025-SustainabilityReport-EN.pdf) (copy of the Group's report dated 16/03/2026 hosted by a third party), "Key figures - Our people", p.56 (verified on rendered image): Total headcount (total workforce excl. externals) 7,731 (2024: 7,973); of which regular staff 7,476 (7,667); Number of employees (FTE, total workforce excluding externals) 7,390 (7,595). Total workforce includes regular staff, temporary staff, trainees, apprentices and graduates.

#### Reliability ratings (employees)
- EFG 3,225 FTE: High (AR, stated twice plus CEO text; own figure).
- JB 7,390 FTE: High (AR twice, SR once, consistent).
- JB headcount 7,731 / 7,476: Medium-High (SR is a non-financial report, not part of the audited financial statements; limited assurance may apply; copy from third-party host).
- EFG headcount 3,101: Low as a group total (scope excludes Australia and NZ subsidiaries).

### Inferences
- Recommend FTE: EFG 3,225; Julius Baer 7,390. Rationale: both are labelled "number of employees (FTE)" in the AR's key figures at 31/12/2025, are group-wide, and are comparable between the two firms. If the analyst's column strictly means headcount, JB can be filled with 7,731 (workforce excl. externals), but EFG has no comparable group-wide headcount published in the sources read; flag as NOT FOUND for headcount and keep FTE with a note.
- Julius Baer's FTE fell due to the Brazil sale; EFG's rose partly because of the acquisitions (Cité Gestion from 6 Oct 2025, ISG from 31 Jul 2025).

### Gaps
- EFG group-wide total headcount (persons) at 31/12/2025: NOT FOUND in the AR; the sustainability report figure (3,101) excludes Shaw and Partners (Australia) and ISG (NZ).
- Official juliusbaer.com URLs for the JB AR/SR PDFs not retrievable (403); third-party-hosted copies used.

---

## 4. General attributes and comparability flags

### Takeaway
Both report in CHF under IFRS with a 31 December year-end; FY2025 data are available for both (EFG AR for 2025; JB AR published 16 March 2026). Both are exposed to one-off effects in 2025 (EFG: insurance recovery, legacy matter provision, acquisitions; JB: Brazil sale, credit losses).

### Cited Findings
- Reporting currency CHF; year end 31 December; both statements "for the year ended 31 December 2025" — [EFG AR p.120](https://a.storyblok.com/f/272522/x/b7b18673fe/efg_annual_report_2025.pdf); [JB AR p.130](https://vpr.hkma.gov.hk/statics/assets/doc/100301/ar_25/ar_25_eng.pdf) (IFRS; JB columns "2025 CHF m / 2024 CHF m"). EFG consolidated entities are IFRS (audit report p.227).
- EFG listing: SIX Swiss Exchange main standard, ticker EFGN, ISIN CH0022268228 (EFG AR p.35). JB: SIX, ticker BAER, SLI member ([JB AR p.2 "Our company"](https://vpr.hkma.gov.hk/statics/assets/doc/100301/ar_25/ar_25_eng.pdf)).
- EFG one-offs: provision for legacy matter CHF 59.5m and insurance recovery gain (CHF 45.4m in letter p.7 vs CHF 54.5m in review p.30/notes p.135); CET1 ratio 14.0% impacted by the legacy provision and share buybacks (p.30-31); Cité Gestion (completed 6 Oct 2025, consideration CHF 134.6m, pp.222-223) and ISG (31 Jul 2025, pp.222) acquisitions.
- JB one-offs: Brazil sale completed March 2025 (CHF 99m net impact on net profit, AR p.9), net credit losses CHF 212.5m (CHF 169.9m net of tax), release of tax provisions in 2024 distorting the 2024 comparison (AR p.9, p.5 footnote 2). No Signa mention found in the FY2025 AR text.
- GICS "Capital Markets" classification: stated by the analyst; not verified by a retrieved source.

### Inferences
- 2024 vs 2025 comparisons are distorted at JB by Brazil/credit losses/tax effects; for FY2025 size metrics alone, the IFRS figures above are fine but should be annotated.

### Gaps
- GICS classification not verified by a primary source.

---

## Summary table for the analyst (EUR m; revenues at ECB 2025 average 0.93703, market cap at ECB 30/09/2025 0.9364)

| Metric | EFG International | Julius Baer | Reliability |
|---|---|---|---|
| Net interest income (CHF m / EUR m) | 325.9 / 347.8 | 124.6 / 133.0 | High |
| Net fee & commission income | 782.0 / 834.6 | 2,314.3 / 2,469.8 | High |
| NII + net fees (recommended column) | 1,107.9 / 1,182.4 | 2,438.9 / 2,602.8 | High |
| Operating income IFRS (alt.) | 1,669.0 / 1,781.2 | 3,760.4 / 4,013.1 (adjusted 3,860.9 / 4,120.4) | High |
| Market cap 30/09/2025 (price x net shares) | 4,825.8 / 5,153.5 | 11,266.6 / 12,031.8 | Medium |
| Employees FTE 31/12/2025 | 3,225 | 7,390 (headcount 7,731) | High |

Spot (31/12/2025, 0.9314) EUR equivalents are in the tables 1C and 1G. Date accessed for all sources: 2026-11-23.
