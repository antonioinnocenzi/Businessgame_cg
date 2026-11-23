# Average market capitalisation over Q3 2025 (1 Jul - 30 Sep 2025): BPER, MPS, Poste Italiane, EFG International, Julius Baer

Date accessed for all sources: 2026-11-23. All figures are researcher calculations (daily raw close x shares in force, EUR millions), not company-published numbers. Research only; no Excel file touched. A daily audit file (ticker, date, raw close, shares in force, ECB rate, market cap) is saved next to this note: `mktcap_media_q3_2025_gruppoB_dati_giornalieri.csv` (325 rows = 5 tickers x 65 days).

## 1. Summary table and method (all five companies)

### Takeaway
Q3 2025 average market cap (arithmetic mean of 65 daily values, issued shares in force each day): BPER EUR 15,839m; Gruppo MPS EUR 11,595m; Poste Italiane EUR 25,264m; EFG International EUR 5,202m; Julius Baer EUR 12,381m. For BPER and MPS the average is far below the 30/09/2025 point value because the share count rose sharply during the quarter (exchange offers for Banca Popolare di Sondrio and Mediobanca), so a constant-share-count shortcut would be wrong for these two.

### Cited Findings

**Method (applied identically to all five)**
- Prices: Yahoo Finance chart API, daily interval, raw "close" field (unadjusted; no splits in the period, dividends not adjusted), window 2025-07-01 to 2025-09-30 inclusive. Every ticker returned 65 trading-day bars in that window (a bar dated 2025-10-01 returned by the query was excluded). BPE.MI, BMPS.MI, PST.MI (Euronext Milan, EUR): no bar on Fri 15 Aug 2025 (Milan market holiday; inferred from the absence of a bar, calendar not separately checked). EFGN.SW, BAER.SW (SIX, CHF): no bar on Fri 1 Aug 2025 (Swiss National Day). No missing/null closes. — [Yahoo BPE.MI](https://query1.finance.yahoo.com/v8/finance/chart/BPE.MI?period1=1751328000&period2=1759276800&interval=1d), [BMPS.MI](https://query1.finance.yahoo.com/v8/finance/chart/BMPS.MI?period1=1751328000&period2=1759276800&interval=1d), [PST.MI](https://query1.finance.yahoo.com/v8/finance/chart/PST.MI?period1=1751328000&period2=1759276800&interval=1d), [EFGN.SW](https://query1.finance.yahoo.com/v8/finance/chart/EFGN.SW?period1=1751328000&period2=1759276800&interval=1d), [BAER.SW](https://query1.finance.yahoo.com/v8/finance/chart/BAER.SW?period1=1751328000&period2=1759276800&interval=1d)
- FX: ECB daily EUR/CHF reference rate (CHF per EUR), 66 fixings in the quarter, all 65 SIX trading days covered; simple mean 0.93527 (all 66 fixings), 0.93533 (the 65 SIX days). EUR = CHF / rate. — [ECB Data Portal](https://data-api.ecb.europa.eu/service/data/EXR/D.CHF.EUR.SP00.A?startPeriod=2025-07-01&endPeriod=2025-09-30&format=csvdata)
- Market cap each day = raw close x shares in force that day (step function at each issue date); then the arithmetic mean across the 65 days. For CHF stocks the daily CHF cap is converted at that day's ECB rate before averaging (primary method); the alternative (mean CHF cap / mean ECB rate) differs by under 0.01%.
- Share counts: from the primary company notices read for this note (BPER, MPS) and the share counts already established in the earlier notes (Poste, EFG, Julius Baer), see sections 2-6.

**Result table (EUR m)**

| Company | Trading days | Mean raw close (local) | Share count used (issued) | Avg mkt cap Q3, issued shares | Avg mkt cap Q3, ex-treasury | Point value 30/09/2025 (issued) | Reliability |
|---|---|---|---|---|---|---|---|
| BPER (BPE.MI) | 65 | EUR 8.5931 | 1,421,624,324 to 17/07; 1,803,892,864 from 18/07; 1,949,849,964 from 01/08; 1,964,323,646 from 14/08 | **15,839** | 15,832 | 18,535 (notes: 18,536 on 1,964,386,302 sh.) | High on shares, Medium-High on price |
| Gruppo MPS (BMPS.MI) | 65 | EUR 7.6241 | 1,259,689,706 to 12/09; 2,542,991,283 from 15/09; 3,038,418,183 from 29/09 | **11,595** (recommended) | 11,593 | 22,910 | High on shares, Medium-High on price |
| Poste Italiane (PST.MI) | 65 | EUR 19.3426 | 1,306,110,000 (constant) | **25,264** | 25,032 | 26,370 | Medium-High |
| EFG International (EFGN.SW) | 65 | CHF 15.8652 (EUR-equivalent daily 16.96) | 306,687,711 (confirmed 30/06/2025; 307,100,183 at 31/12/2025) | **5,202** (CHF 4,866m at mean close) | about 5,052 to 5,113 (mid 5,083), see section 5 | 5,299 on 306.69m issued (notes: 5,306 on 307.10m issued; 5,154 net of 31/12 treasury) | Medium |
| Julius Baer (BAER.SW) | 65 | CHF 56.2169 (EUR-equivalent daily 60.10) | 206,001,780 (constant) | **12,381** (CHF 11,581m at mean close) | 12,320 | 12,091 (notes: 12,091 issued; 12,032 net) | Medium-High |

Ex-treasury figures use these treasury proxies: BPER 839,349 (30/06/2025, parent); MPS 233,002 (financial-statement date, 31/12/2025); Poste 11,994,110 (31/12/2025 = holding after June 2025 buyback tranche); Julius Baer 1,006,012 (31/12/2025); EFG not fixed (range, see section 5).

**Cross-check against month-end and monthly averages (EUR m, issued shares in force)**

| | July avg | Aug avg | Sep avg | Mean of 3 month-end values (31/07, 29/08, 30/09) | Daily-average method | Month-end minus daily |
|---|---|---|---|---|---|---|
| BPER | 12,388 | 17,355 | 18,070 | 17,184 | 15,839 | +8.5% |
| MPS | 8,940 | 10,087 | 15,741 | 14,065 | 11,595 | +21.3% |
| Poste | 23,840 | 26,049 | 26,037 | 25,759 | 25,264 | +2.0% |
| EFG | 5,136 | 5,244 | 5,233 | 5,277 | 5,202 | +1.4% |
| Julius Baer | 12,160 | 12,657 | 12,360 | 12,340 | 12,381 | -0.3% |

- The month-end shortcut overstates BPER and MPS because the 30/09 value carries the full post-offer share count while most of the quarter carried a smaller one. For the three stable-share-count names it is within about 2%.
- Average versus point value: Q3 average is below the 30/09 value by 14.6% (BPER), 49.4% (MPS), 4.2% (Poste), 1.8% (EFG); above it by 2.4% (Julius Baer).

### Inferences
- Use the daily-average, shares-in-force figures as primary. For a peer-group table on an "average Q3 market cap" basis the issued-share figure is the headline; ex-treasury is given for completeness (differences: BPER 0.05%, MPS 0.02%, Poste 0.9%, Julius Baer 0.5%, EFG about 1.7-2.9%).

### Gaps
- Daily prices rest on a single source (Yahoo Finance, which relays exchange data). The five 30/09/2025 closes reproduce the closes in the earlier notes (9.436; 7.54; 20.19; 16.18; 54.96), which were cross-checked there against Digrin, a news wrap and the MPS annual report; I did not obtain an independent daily series for the other 64 days (Stooq blocked; Borsa Italiana / SIX history pages not tried). Reliability of prices therefore Medium-High.
- Official exchange (Borsa Italiana / SIX) closing-price files not retrieved.

## 2. BPER Banca (BPE.MI)

### Takeaway
BPER's share count changed three times in Q3 2025: it rose from 1,421,624,324 to 1,964,323,646 (+38%) through the exchange offer for Banca Popolare di Sondrio (18 Jul and 1 Aug) and a conversion of AT1 convertible notes (14 Aug). Average Q3 market cap: EUR 15,839m on issued shares in force (EUR 15,832m ex-treasury); 30/09/2025 point value EUR 18,535m.

### Cited Findings
- Share count before the offer: 1,421,624,324 ordinary shares (share capital EUR 2,121,637,109.40). On 18 Jul 2025 BPER issued 382,268,540 shares (to holders of 263,633,476 BP Sondrio shares tendered at the end of the acceptance period, 11 Jul); on 1 Aug 2025 it issued a further 145,957,100 shares (100,660,069 BP Sondrio shares tendered in the reopening, ended 25 Jul). Count from 1 Aug: 1,949,849,964 (EUR 2,909,962,900.57). — [BPER press release 4 Aug 2025, art. 85-bis communication](https://group.bper.it/documents/133577364/2795028367/20250804_Comunicato+Stampa+variazione+capitale+BPER_ENG.pdf/99fb2f85-7c65-f6a1-e561-d4860fee6603?t=1754321428837); same text in [BPER Half-Year Report 30 Jun 2025](https://www.emarketstorage.it/sites/default/files/comunicati/2025-08/20250812_171351.pdf)
- A further 14,473,682 shares were issued on 14 August 2025 on partial voluntary conversion of the EUR 150m Convertible AT1 notes (requests received by 31 Jul 2025); count after: 1,964,323,646 (EUR 2,953,383,946.57). Communication dated 11 Sep 2025. — [BPER art. 85-bis communication, 11 Sep 2025](https://www.emarketstorage.it/sites/default/files/comunicati/2025-09/20250911_172055.pdf)
- The EUR 2,953,383,946.57 capital also appears in the footer of the Q3 2025 results release (6 Nov 2025); 1,963,573,335 shares were "circolanti" (outstanding, excluding treasury) on 5 Nov 2025. — [BPER Q3 2025 release](https://www.emarketstorage.it/sites/default/files/comunicati/2025-11/20251106_173922.pdf)
- The count then reached 1,964,386,302 at 31/12/2025 (a +62,656-share conversion after 14 Aug; its date is not stated in the documents I read, a later communication dated 16 Dec 2025 shows the position at 28 Nov 2025 per a search summary, not opened) — [BPER Corporate Governance Report 2025](https://www.emarketstorage.it/sites/default/files/comunicati/2026-04/20260401_181093.pdf), as quoted in earlier notes.
- Treasury shares: 839,349 held by the parent at 30/06/2025 plus 62,288 BPER shares held by Bibanca. — [BPER Half-Year Report 2025](https://www.emarketstorage.it/sites/default/files/comunicati/2025-08/20250812_171351.pdf), note 13.1
- Calculation (mine): mean raw close 8.5931 (July 7.778; Aug 8.864; Sep 9.199). Mean close by share-count regime: 7.604 (13 days to 17/07), 8.004 (10 days, 18-31/07), 8.661 (9 days, 1-13/08), 9.143 (33 days, 14/08-30/09). Average market cap 15,839.4 (issued) and 15,832.2 (net of 839,349 treasury).
- Alternatives: constant post-offer count 1,964,323,646 for the whole quarter gives EUR 16,880m (+6.6%); constant pre-offer count 1,421,624,324 gives EUR 12,216m (-22.9%). Neither is a true average.
- Point value 30/09/2025: close 9.436 x 1,964,323,646 = EUR 18,535m (ex-treasury about 18,527m); the earlier note's 18,536m used the 31/12 count, difference immaterial.

### Inferences
- Recommend EUR 15,839m (issued) as the Q3 average. The count in force changes on the issue dates (18 Jul, 1 Aug, 14 Aug); shifting each date by one trading day moves the result by well under 0.5%.
- The 14 Aug AT1 conversion (+0.7% of shares) was not in the earlier notes' framing; it is why the count at 30/09 (1,964,323,646) differs slightly from the 1,949,849,964 post-offer figure.

### Gaps
- Exact treasury shares at 30/09/2025 NOT FOUND (30/06: 839,349 parent; 5 Nov derived 750,311 = 1,964,323,646 - 1,963,573,335, assuming no further issuance before 5 Nov). Effect on ex-treasury cap below 0.05%.
- The date of the 62,656-share conversion between 14 Aug and 31 Dec 2025 is not known; if it occurred before 30/09 the average is understated by under 0.01%.

## 3. Gruppo MPS (BMPS.MI)

### Takeaway
The earlier notes treated the jump to 3,038,418,183 shares as happening on 29 Sep 2025. Primary notices show it happened in two steps: +1,283,301,577 shares issued on 15 Sep 2025 (to 2,542,991,283) and +495,426,900 on 29 Sep 2025 (to 3,038,418,183). Pre-offer count 1,259,689,706 applied until 12 Sep. Recommended Q3 average: EUR 11,595m (daily count in force, issued; EUR 11,593m ex-treasury); alternative on the post-offer count for the whole quarter: EUR 23,165m.

### Cited Findings
- 15 Sep 2025 (art. 85-bis release, 19:58): after the first settlement, BMPS issued 1,283,301,577 ordinary shares on that date (506,633,074 Mediobanca shares tendered by 8 Sep); share capital EUR 15,046,746,219.55 = 2,542,991,283 shares; previous 1,259,689,706 shares (EUR 7,453,450,788.44). Capital increase statement registered on 15 Sep. — [BMPS press release 15 Sep 2025](https://www.emarketstorage.it/sites/default/files/comunicati/2025-09/20250915_172191.pdf)
- 29 Sep 2025: following the reopening (closed 22 Sep; 195,588,985 Mediobanca shares tendered), BMPS issued 495,426,900 shares on 29 Sep; capital EUR 17,978,187,186.85 = 3,038,418,183 shares (previous 2,542,991,283). Registered 29 Sep. — [BMPS press release 29 Sep 2025](https://www.emarketstorage.it/sites/default/files/comunicati/2025-09/20250929_172704.pdf)
- Consistency with the annual report count (3,038,418,183; 233,002 treasury shares at the financial statements date) is documented in the earlier note (MPS annual report, PDF p.18 and p.541): [MPS Annual Report 2025](https://gruppomps.it/static/upload/ann/annual-report-gmps-2025-.pdf)
- Calculation (mine): mean raw close 7.6241 (July 7.097; Aug 8.007; Sep 7.827). Mean close by regime: 7.558 (53 days to 12/09), 7.986 (10 days, 15-26/09), 7.569 (2 days, 29-30/09). Average market cap by daily count in force: EUR 11,594.9m issued, EUR 11,593.1m net of 233,002 treasury shares. Monthly: July 8,940; Aug 10,087; Sep 15,741.
- Alternative A (post-offer count 3,038,418,183 for all 65 days): EUR 23,165.2m (net of treasury 23,163.4m).
- Alternative B (pre-offer count 1,259,689,706 for all days): EUR 9,604m (shown for completeness only).
- Timing sensitivity: if the first tranche is counted only from 16 Sep (rather than the issue date 15 Sep) the average is EUR 11,429m (-1.4%); if the second tranche is counted from 30 Sep rather than 29 Sep, EUR 11,537m (-0.5%).
- Point value 30/09/2025: 7.54 x 3,038,418,183 = EUR 22,910m (earlier note; ex-treasury 22,908m).

### Inferences
- Recommend EUR 11,595m (count in force each day). Reasons: (1) market capitalisation on a given day is price x shares then outstanding, and the new shares did not exist before 15 and 29 Sep; (2) Alternative A mechanically applies the post-Mediobanca shares to 11 weeks in which MPS did not own Mediobanca, roughly doubling the figure, so it would not represent the size of the company during the quarter; (3) the MPS price (7.0-8.4) already reflected the offer expectations since the January 2025 announcement, so the average is a true average of what the market valued the then-outstanding equity at, not a pro-forma. If the analyst wants a pro-forma "combined group" size measure, Alternative A (EUR 23,165m) is the closest, but should be labelled as such.
- Note the mismatch with FY2025 flow data: MPS FY2025 revenues include Mediobanca only for Q4 (see earlier notes), whereas Q3 average cap includes the larger share count only from 15/29 Sep.

### Gaps
- Treasury shares at 30/09/2025 NOT FOUND (233,002 at 31/12/2025 used; effect under EUR 2m).
- The new MPS shares' first trading day (15 vs 16 Sep) not verified; sensitivity shown above.
- Daily price from Yahoo only (see section 1).

## 4. Poste Italiane (PST.MI)

### Takeaway
Constant share count in Q3 2025 (1,306,110,000 issued). Average Q3 market cap EUR 25,264m on issued shares; EUR 25,032m net of 11,994,110 treasury shares; 30/09/2025 point value EUR 26,370m (net 26,128m).

### Cited Findings
- Issued shares 1,306,110,000; treasury shares 11,994,110 at 31/12/2025, equal to the holding after the fourth buyback tranche closed 10 Jun 2025, with no purchases afterwards. — [Poste Italiane Annual Report 2025](https://www.media.poste.it/a5fcf632-0c73-4b90-8c47-69e2aff1b51b/file/Annual-Report-2025), PDF p.26 and p.524 (as read in the earlier note)
- Calculation (mine): mean raw close EUR 19.3426 (July 18.253; Aug 19.944; Sep 19.935); average cap 25,263.6 (issued), 25,031.6 (ex-treasury); monthly 23,840 / 26,049 / 26,037.
- 30/09 close 20.19 matches the earlier note.

### Inferences
- Recommend EUR 25,264m (issued) with 25,032m as the ex-treasury alternative.

### Gaps
- Treasury at 30/09/2025 NOT FOUND (the Q3 interim report could not be downloaded earlier). 11,994,110 (31/12/2025, equal to the post-10 June holding, no purchases afterwards) is used; any employee share deliveries between June and September would only have lowered it, so the effect on the ex-treasury figure is under about 0.1%.

## 5. EFG International (EFGN.SW)

### Takeaway
Average Q3 market cap: CHF 4,866m = EUR 5,202m on issued shares (306,687,711), converting each day at the ECB rate. Ex-treasury figure is uncertain because the 30/09/2025 treasury count was not found: bracketing values give EUR 5,113m (30/06 treasury, 5,236,965) to EUR 5,052m (31/12 treasury, 8,844,832); midpoint about EUR 5,083m (estimate, not a sourced figure). 30/09/2025 point value EUR 5,299m on issued shares.

### Cited Findings
- At 30 June 2025: 306,687,711 registered shares issued (CHF 0.50 nominal), less 5,236,965 treasury shares, i.e. 301,450,746 outstanding (the 6,000,000-share cancellation from the 2023/24 buyback was therefore already completed by 30/06: 312,687,711 at 31/12/2024). — [EFG International Half-Year Report 2025](https://www.efginternational.com/doc/jcr:2fdb6284-daef-4692-83b0-c93840dea74a/lang:en/EFGI_2025_Half_Year_Report_EN.pdf), Note 19 "Share capital" and key figures
- At 31 Dec 2025: 307,100,183 issued (412,472 shares issued for RSUs during the year, timing within 2025 not stated), treasury 8,844,832 (earlier note, EFG AR 2025 pp.35, 37, 182): [EFG Annual Report 2025](https://a.storyblok.com/f/272522/x/b7b18673fe/efg_annual_report_2025.pdf). 1,013,331 treasury shares were delivered to ISG sellers on 31 Jul 2025 and 2,768,036 to Cité Gestion sellers on 6 Oct 2025 (same AR Note 57, per earlier note).
- Calculation (mine): mean raw close CHF 15.8652 (July 15.614; Aug 16.056; Sep 15.955). Average market cap on 306,687,711 issued shares: CHF 4,865.7m; EUR 5,202.0m with daily ECB conversion (EUR 5,202.1m using mean CHF cap / mean ECB rate 0.93533). If 307,100,183 issued shares are used for the whole quarter: EUR 5,209m (+0.13%).
- Ex-treasury (daily ECB conversion): on 5,236,965 treasury shares EUR 5,113.2m (CHF 4,782.6m at mean close); on 8,844,832 treasury shares EUR 5,052.0m (CHF 4,725.3m).
- 30/09/2025 point value: 16.18 x 306,687,711 / 0.9364 = EUR 5,299m (issued); on 301,450,746 outstanding (30/06 count) EUR 5,209m; the earlier note's EUR 5,154m used the 31/12 net count and EUR 5,306m the 31/12 issued count.

### Inferences
- Recommend EUR 5,202m (issued shares). EFG's own key-figure market cap convention (net of treasury, per the earlier note) would give roughly EUR 5,052m to 5,113m; if the analyst's table is net-of-treasury for the Swiss pair, state the range or use the midpoint EUR 5,083m flagged as an estimate. Julius Baer's own convention is issued shares, so issued shares keep the two Swiss firms consistent with each other.

### Gaps
- EFG treasury shares at 30/09/2025 NOT FOUND (quarterly figures not published; EFG buyback progress page returned HTTP 403).
- Date of the 412,472-share issuance for RSUs unknown (affects the issued count by 0.13% at most).

## 6. Julius Baer (BAER.SW)

### Takeaway
Constant issued share count 206,001,780. Average Q3 market cap: CHF 11,581m = EUR 12,381m (daily ECB conversion; EUR 12,381m also via average rate); EUR 12,320m net of 1,006,012 treasury shares; 30/09/2025 point value EUR 12,091m (issued), 12,032m (net).

### Cited Findings
- Issued shares 206,001,780, unchanged at 31/12/2024 and 31/12/2025; treasury 1,006,012 (31/12/2025) and 1,143,688 (31/12/2024). — [Julius Baer Annual Report 2025 (HKMA-hosted copy)](https://vpr.hkma.gov.hk/statics/assets/doc/100301/ar_25/ar_25_eng.pdf), Key figures p.5, Note 14 p.161 (earlier note)
- Calculation (mine): mean raw close CHF 56.2169 (July 55.044; Aug 57.696; Sep 56.099); average cap EUR 12,380.8m issued (daily conversion), EUR 12,381.4m via mean CHF cap 11,580.8 / 0.93533; EUR 12,320.4m net of 1,006,012 treasury (12,312.1m using 1,143,688). Monthly averages 12,160 / 12,657 / 12,360.

### Inferences
- Recommend EUR 12,381m (issued), consistent with Julius Baer's own market-cap convention; ex-treasury EUR 12,320m.

### Gaps
- Treasury at 30/09/2025 NOT FOUND (31/12 values used; effect about 0.5%).
- Official juliusbaer.com PDF not retrievable (403) in earlier research; HKMA copy used.
