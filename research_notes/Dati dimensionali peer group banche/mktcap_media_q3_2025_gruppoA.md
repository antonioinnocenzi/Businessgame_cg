# Average market capitalisation over Q3 2025 (1 Jul - 30 Sep 2025, all trading days) - Banca Mediolanum, Banco BPM, FinecoBank, UniCredit, Intesa Sanpaolo

Access date for all sources: 2026-11-23. Currency EUR. EUR millions unless stated. Research only; no Excel file touched. Companion file with the full daily series (65 trading days, 5 closes plus estimated treasury shares per day): `mktcap_media_q3_2025_gruppoA_daily_closes.csv` (same folder).

Method applied to all five: arithmetic mean of the RAW (unadjusted) daily close over every trading day 01/07/2025-30/09/2025 (65 days: 23 in July, 20 in August, 22 in September; Borsa Italiana was closed on 15 August, which is absent from the data; no null closes), multiplied by shares. Primary figure = mean close x ISSUED shares (all shares, treasury not deducted, Borsa Italiana convention). Secondary figure = mean over days of (daily close x (issued shares - treasury shares on that day)), "ex-treasury". Price source for all: Yahoo Finance chart API, field `close` of `indicators.quote` (not `adjclose`), e.g. [BMED.MI](https://query1.finance.yahoo.com/v8/finance/chart/BMED.MI?period1=1751328000&period2=1759363200&interval=1d), same pattern for BAMI.MI, FBK.MI, UCG.MI, ISP.MI (unofficial endpoint, retrieved 2026-11-23; query window also returned 1 Oct 2025, which was dropped).

## 1. Q3 2025 average market cap per company (headline table)

### Takeaway
Average Q3 2025 market cap on issued shares (EUR m): Banca Mediolanum 12,044.4; Banco BPM 17,324.1; FinecoBank 11,419.4; UniCredit 99,285.3; Intesa Sanpaolo 93,835.2. Ex-treasury (day-by-day where possible) the figures are 0.01% to 1.4% lower. All five stocks except Fineco rallied strongly through the quarter, so the Q3 daily average is below the 30/09/2025 point value by 1.1% (UniCredit), 5.2% (Mediolanum), 6.1% (Intesa) and 10.1% (Banco BPM); Fineco's average is 1.5% above its 30/09 value.

### Cited Findings

| | Mean raw close (EUR), 65 days | Shares issued used | Avg mkt cap, ISSUED (EUR m) | Avg mkt cap, EX-TREASURY (EUR m) | Avg treasury shares in Q3 | 30/09/2025 close (EUR) | 30/09/2025 cap, issued (EUR m) | 30/09/2025 cap, ex-treasury (EUR m) |
|---|---|---|---|---|---|---|---|---|
| Banca Mediolanum (BMED.MI) | 16.1586 | 745,386,391 | **12,044.4** | 11,944.5 | 6,181,223 (0.83%), constant | 17.05 | 12,708.8 | 12,603.4 |
| Banco BPM (BAMI.MI) | 11.4337 | 1,515,182,126 | **17,324.1** | 17,203.3 | ~10.55m (0.70%), partly assumed | 12.725 | 19,280.7 | 19,130.4 |
| FinecoBank (FBK.MI) | 18.6721 | 611,575,321 | **11,419.4** | 11,417.9 | ~0.08m (0.01%), approximate | 18.405 | 11,256.0 | 11,254.5 |
| UniCredit (UCG.MI) | 63.7394 | 1,557,675,176 | **99,285.3** | 98,649.0 | ~9.67m (0.62%), day-by-day from buyback releases | 64.47 | 100,423.3 | 98,650.1 |
| Intesa Sanpaolo (ISP.MI) | 5.2706 | 17,803,670,501 | **93,835.2** | 92,513.4 | ~249.1m (1.40%), day-by-day, partial (see Q3) | 5.614 | 99,949.8 | 97,977.0 |

(Unrounded means: BMED 16.158645, BAMI 11.433704, FBK 18.672106, UCG 63.739428, ISP 5.270606; rounding of means to 4 decimals changes caps by <0.1 m.)

Further statistics (min/max close in Q3, EUR): BMED 14.28/17.59; BAMI 9.824/12.98; FBK 17.635/19.605; UCG 55.93/69.49; ISP 4.845/5.642 (Q3 only; the 1 Oct close of 5.694 was excluded). Monthly average market cap on issued shares (Jul / Aug / Sep, EUR m): BMED 11,012.9 / 12,532.6 / 12,679.0; BAMI 15,686.0 / 17,663.6 / 18,728.0; FBK 11,400.7 / 11,513.5 / 11,353.3; UCG 92,224.5 / 104,485.0 / 101,939.9; ISP 88,950.2 / 96,069.5 / 96,911.0 (all computed from the Yahoo series above).

- The 30/09/2025 point values on issued shares coincide with Borsa Italiana's published 30 Sep 2025 capitalisation: BMED 12,708.8, BAMI 19,280.7, FBK 11,256.0, UCG 100,423.3, ISP 99,949.8 - [Borsa Italiana FTSE MIB statistics September 2025](https://www.borsaitaliana.it/borsaitaliana/statistiche/statistiche-indici/spmibstat/2025/ftsemibstat202509.en.pdf)
- Yahoo closes also reproduce Borsa Italiana's 31/07 and 29/08 capitalisations exactly when multiplied by the share counts above (e.g. BAMI 11.20 x 1,515.182 m = 16,970.0; ISP 5.375 x 17,803.67 m = 95,694.7; UCG 64.63 x 1,557.675 m = 100,672.5) - [Borsa Italiana FTSE MIB statistics August 2025](https://www.borsaitaliana.it/borsaitaliana/statistiche/statistiche-indici/spmibstat/2025/ftsemibstat202508.en.pdf) and the September file above. This validates three of the 65 prices per stock independently and confirms the exchange used the same share count at each month-end.

### Inferences
- Recommended peer-group table values (issued shares, Borsa convention): 12,044; 17,324; 11,419; 99,285; 93,835 (EUR m). If the analyst's convention elsewhere is ex-treasury (as used for the 30/09 UniCredit and BPER values in the companion notes), use the ex-treasury column but state that Intesa's and Banco BPM's treasury inputs are partial/assumed.
- Quarter-average figures are lower than 30/09 figures for BPM (-10.1%), UniCredit (-1.1%), Mediolanum (-5.2%), Intesa (-6.1%); Fineco is +1.5%. Anyone comparing the Q3-average column with revenue or other 30/09 figures should note the different dates.

### Gaps
- Daily prices rest on a single source (Yahoo, unofficial endpoint); only three dates per stock (31/07, 29/08, 30/09) were independently verified against Borsa Italiana. Borsa Italiana/Euronext historical daily close pages were not retrieved (bot-blocked or JS-only).

## 2. Share counts and whether they changed during Q3 2025

### Takeaway
The issued share count was constant throughout Q3 2025 for all five companies, so the primary (issued) figure is exact in terms of share count, with no need for a period-appropriate adjustment. Corrections to the companion notes: Banca Mediolanum had 745,386,391 shares in Q3 2025 (not the 745.41 m of March 2026; effect on the 30/09 cap -0.5 m, 12,708.8 instead of 12,709.3), and UniCredit's 1,561,686,963 shares only arose from a free capital increase in February 2026, so 1,557,675,176 is right for Q3.

### Cited Findings
- **Banca Mediolanum**: share capital EUR 600,698,453.40 divided into 745,386,391 shares, of which 6,181,223 treasury shares, at 30/06/2025 and again at 30/09/2025; shares outstanding net of treasury at 30/09/2025: 739,205,168; "no purchases of own shares in the period" - [Banca Mediolanum H1 2025 consolidated report](https://www.bancamediolanum.it/static-assets/documenti/file/it/2025/09/09/RelazioneSemestraleConsolidataBancaMedal30062025_IT.pdf) (equity section) and [Resoconto intermedio 9M 2025](https://www.bancamediolanum.it/static-assets/documenti/file/it/2025/12/15/BM_Resoconto_Intermedio_9M2025.pdf) (section "Il patrimonio netto, le azioni proprie" and dividend paragraph); same numbers in [Pillar III 3Q 2025](https://www.bancamediolanum.it/static-assets/documenti/file/it/2025/12/19//PillarIII_30settembre2025.pdf). Constant across Q3. Small later increases (745,411,891 then 745,413,891 per the companion notes) are post-Q3 stock-plan issues.
- **Banco BPM**: 1,515,182,126 shares issued (companion notes; share capital EUR 7.1 bn); the exchange's capitalisation at 31/07, 29/08 and 30/09 divides to the same count (e.g. 19,280.7 / 12.725 = 1,515.18 m). Treasury: 10,446,947 shares (0.69%) at 23/09/2025 and a purchase of 1,362,726 shares on 24/09/2025 (average EUR 12.474989, EUR 17.0 m, programme concluded in one day) giving about 11.81 m (0.8%) - [Banco BPM press release 23/09/2025](https://gruppo.bancobpm.it/media/dlm_uploads/2025.09.23_CS-Avvio-acquisto-azioni-proprie.pdf), [Teleborsa 25/09/2025](https://www.teleborsa.it/News/2025/09/25/banco-bpm-acquista-1-362-726-azioni-proprie-e-conclude-il-programma-271.html); 11,808,522 at 31/12/2025 per the companion notes (consistent within about 1,200 shares).
- **FinecoBank**: 611,575,321 ordinary shares (share capital EUR 201,819,855.93), the same count at 31/03/2025 (Consob), in the 2025 Registration Document and at 31/12/2025 (the decline from 611,890,603 at 31/12/2024 happened before Q3). Treasury shares 81,682 (0.0134%) per the 2025 Registration Document (date of that count not stated in the search extract; later 71,382 per the 2026 AGM notice) - [Fineco Registration Document 2025](https://images.fineco.it/cert/DocumentoRegistrazione2025.pdf), [AGM 2026 notice](https://images.finecobank.com/docs/pdf/pub/corporate/governance/2026/it/avviso-di-convocazione-290426.pdf) (both via search snippet, not opened); [Consob share capital page](https://www.consob.it/web/area-pubblica/w/finecobank-banca-fineco-s.p.a.-capitale-sociale).
- **UniCredit**: 1,557,675,176 ordinary shares since the free capital increase of 10/02/2025 (6,255,326 new shares), unchanged until a further free capital increase of 4,011,787 shares resolved on 8/02/2026 (to 1,561,686,963) and the cancellation of 53,733,948 treasury shares in February 2026 (to 1,507,953,015). So the Q3 2025 count is constant at 1,557,675,176 - [UniCredit share information page](https://www.unicreditgroup.eu/en/investors/equity-investors/share-information.html); [Consob share capital page](https://www.consob.it/web/consob-and-its-activities/w/unicredit-spa-capitale-sociale-1) (1,557,675,176).
- **Intesa Sanpaolo**: 17,803,670,501 ordinary shares in issue throughout 2025 until the cancellation of 390,280,888 own shares on 22/10/2025 (after Q3) - companion notes, [Intesa number of shares](https://group.intesasanpaolo.com/en/investor-relations/shares-dividends/number-shares-historical-figures).

### Inferences
- Because the count is constant, the "day-by-day" issue only affects the ex-treasury figures (buybacks changed treasury holdings during Q3 at UniCredit and Intesa).

### Gaps
- Fineco treasury count dates and Banco BPM treasury count for 1 July - 22 September 2025 not found; BPM's 10,446,947 is the 23/09/2025 figure applied backwards to 1 July (assumption: no BPM purchases/deliveries in between; not verified). Effect of this assumption on BPM's ex-treasury average is at most about +/-0.1%.

## 3. Treasury shares day-by-day for UniCredit and Intesa (ex-treasury figures)

### Takeaway
Both banks ran large buybacks during Q3, so ex-treasury market cap moved differently from issued market cap. I reconstructed daily cumulative treasury holdings from the companies' own buyback execution releases and computed the ex-treasury average day-by-day: UniCredit 98,649.0 (0.64% below issued), Intesa 92,513.4 (1.40% below issued, partial coverage). Using the mean close times the 30/09 ex-treasury count instead would understate the average ex-treasury cap (UniCredit 97,532 and Intesa 91,984).

### Cited Findings
- **UniCredit**: First Tranche of the SBB 2024 Residual started 25/07/2025 and completed 26/09/2025; 27,505,165 shares bought in total (EUR 1,799,999,942.71). I parsed all daily purchases from the nine weekly releases (25/07-01/08, 04-08/08, 11-14/08, 18-22/08, 25-29/08, 01-05/09, 08-12/09, 15-19/09, 22-26/09) and the daily sum reproduces 27,505,165 exactly. Cumulative treasury: 0 until 24/07; 3,918,000 at 01/08; 9,270,500 at 22/08; 14,160,500 at 29/08; 22,391,040 at 19/09; 27,505,165 at 26-30/09. "Excluding treasury shares purchased in the context of the buy-back programme, UniCredit total number of outstanding shares is equal to 1,530,170,011" - [UniCredit 29/09/2025 release](https://www.unicreditgroup.eu/en/press-media/press-releases-price-sensitive/2025/september/concluded-the-first-tranche-of-the-share-buy-back-2024-residual-.html); weekly releases e.g. [25/07-01/08](https://www.unicreditgroup.eu/en/press-media/press-releases-price-sensitive/2025/august/unicredit--update-on-the-execution-of-the-share-buy-back-program.html) (same URL pattern with suffixes 0, 1, 2 under /2025/august/ and none, 0, 1, 2 under /2025/september/). The October release confirms that total treasury holding = first tranche + second tranche (29,814,487 = 27,505,165 + 2,309,322 at 24/10/2025), i.e. no other treasury shares were held at 30/09 - [UniCredit 23-24/10/2025 release](https://www.unicreditgroup.eu/en/press-media/press-releases-price-sensitive/2025/october/unicredit--update-on-the-execution-of-the-share-buy-back-program.html). Result: average ex-treasury shares about 1,548.0 m; average ex-treasury market cap 98,649.0 EUR m.
- **Intesa Sanpaolo**: buyback programme for annulment (EUR 2 bn) launched 2/06/2025. Cumulative purchases per the weekly releases: 179,421,941 at 04/07; 193,796,195 at 11/07; 208,573,311 at 18/07; 219,401,073 at 25/07; 221,922,765 at 01/08; 223,738,546 at 08/08 and 15/08; 225,658,799 at 22/08; 270,417,483 at 29/08; 292,650,582 at 05/09; 300,847,416 at 19/09; 323,094,331 at 26/09; 340,314,386 at 03/10. I parsed daily purchases from the weekly releases for 30/06-03/10 (zero days shown as dashes) and reconciled them to those cumulative figures (cumulative at close of 27/06 = 164,956,101, consistent in all weeks). Treasury from this programme: 172.5 m at 01/07 rising to 327.6 m at 30/09 - [Intesa release 6/10/2025](https://group.intesasanpaolo.com/en/investor-relations/press-releases/2025/10/20251006-exec4bb17-uk) and the weekly releases of the same series ([7/07](https://group.intesasanpaolo.com/en/investor-relations/press-releases/2025/07/20250707-exec4bb5-uk), [14/07](https://group.intesasanpaolo.com/en/investor-relations/press-releases/2025/07/20250714-exec4bb6-uk), [21/07](https://group.intesasanpaolo.com/en/investor-relations/press-releases/2025/07/20250721-exec4bb7-uk), [28/07](https://group.intesasanpaolo.com/en/investor-relations/press-releases/2025/07/20250728-exec4bb8-uk), 4/08 (bb9), 11/08 (bb10), 18/08 (bb11), 25/08 (bb12), 1/09 (bb13), 8/09 (bb14), 22/09 (bb15), 29/09 (bb16), same URL pattern). Additionally a separate programme for employee plans bought 23,800,000 shares between 8 and 15/09/2025 (Group total; 16,545,236 by the parent) - [Intesa release 16/09/2025](https://group.intesasanpaolo.com/en/investor-relations/press-releases/2025/09/20250916-endbb0925-uk); daily split of these 23.8 m not parsed, spread evenly over the six trading days 8-15/09. Total treasury at 30/09 used: 351.4 m (2.0%), versus 327.6 m in the companion notes (which omitted the employee-plan purchase). Result: ex-treasury 30/09 cap 97,977.0 (companion notes: 98,111); average ex-treasury cap 92,513.4.

### Inferences
- The buyback weekly series for Intesa is missing the week of 8-12/09 (no release, consistent with the bank buying the employee-plan shares instead) and shows a dash for days without purchases; reconciliation with the cumulative totals shows no gaps.
- Purchases are taken on trade date (the releases report trade-date executions); settlement is T+2, which would shift treasury shares by two days and has negligible effect on the average.

### Gaps
- Intesa's pre-existing residual treasury position (own shares held for incentive plans before 2 June 2025) was not found; ex-treasury results for Intesa therefore slightly overstate outstanding shares (understate the treasury effect). The issued-shares figure is not affected.
- Employee-plan share deliveries by Intesa during Q3 (which would reduce treasury) were not found; not modelled.

## 4. Cross-check: average of the three month-end market caps (31/07, 29/08, 30/09)

### Takeaway
The mean of the three Borsa Italiana month-end capitalisations is 2-4% above the daily-average figure for four of five banks (and 0.25% below for Fineco), because prices rose through the quarter and the daily average weights July's lower prices equally with the 20-22 day months. The three-point average is not a substitute for the daily average here.

### Cited Findings
Month-end capitalisation on issued shares (Borsa Italiana, EUR m) - [August 2025 stats](https://www.borsaitaliana.it/borsaitaliana/statistiche/statistiche-indici/spmibstat/2025/ftsemibstat202508.en.pdf) (31/07 and 29/08) and [September 2025 stats](https://www.borsaitaliana.it/borsaitaliana/statistiche/statistiche-indici/spmibstat/2025/ftsemibstat202509.en.pdf) (30/09):

| | 31/07 | 29/08 | 30/09 | Average of 3 | Daily average (issued) | Difference |
|---|---|---|---|---|---|---|
| Banca Mediolanum | 11,553.5 | 12,880.3 | 12,708.8 | 12,380.9 | 12,044.4 | +2.8% |
| Banco BPM | 16,970.0 | 17,765.5 | 19,280.7 | 18,005.4 | 17,324.1 | +3.9% |
| FinecoBank | 11,448.7 | 11,467.0 | 11,256.0 | 11,390.6 | 11,419.4 | -0.25% |
| UniCredit | 100,672.5 | 102,868.9 | 100,423.3 | 101,321.6 | 99,285.3 | +2.0% |
| Intesa Sanpaolo | 94,270.4 | 95,694.7 | 99,949.8 | 96,638.3 | 93,835.2 | +3.0% |

(Yahoo closes x share counts reproduce each of these 15 values to the decimal; the three-point averages were computed by me.)

### Inferences
- The point-in-time 30/09 value exceeds the daily Q3 average by 5.5% (BMED), 11.3% (BAMI), -1.4% (FBK), 1.1% (UCG), 6.5% (ISP) - Fineco's 30/09 value is below its Q3 average because it was the only one of the five that fell in September.

### Gaps
- The July 2025 Borsa Italiana statistics file at the expected URL (`ftsemibstat202507.en.pdf`) actually contains the June 2025 statistics; 31/07 values were taken from the August file instead.

## 5. Reliability by company

### Takeaway
All five average figures on issued shares are High reliability except the dependence on one unofficial price source; ex-treasury figures range from High (Mediolanum, UniCredit) to Medium (Banco BPM, Intesa) to Low-impact (Fineco).

### Cited Findings (source and reasoning per company)

| Company | Issued-share average | Ex-treasury average | Price source | Share-count source | Reliability |
|---|---|---|---|---|---|
| Banca Mediolanum | 12,044.4 | 11,944.5 | Yahoo BMED.MI (65 days) | [H1 2025 report](https://www.bancamediolanum.it/static-assets/documenti/file/it/2025/09/09/RelazioneSemestraleConsolidataBancaMedal30062025_IT.pdf), [9M 2025 report](https://www.bancamediolanum.it/static-assets/documenti/file/it/2025/12/15/BM_Resoconto_Intermedio_9M2025.pdf) | High: share and treasury counts documented at 30/06 and 30/09 (identical); prices tie to Borsa on three dates |
| Banco BPM | 17,324.1 | 17,203.3 | Yahoo BAMI.MI (65 days) | Companion notes (press release FY2025, footnote 54), Borsa-implied count, [23/09/2025 release](https://gruppo.bancobpm.it/media/dlm_uploads/2025.09.23_CS-Avvio-acquisto-azioni-proprie.pdf) | High (issued) / Medium (ex-treasury: treasury count before 23/09 assumed) |
| FinecoBank | 11,419.4 | 11,417.9 | Yahoo FBK.MI (65 days) | [Consob](https://www.consob.it/web/area-pubblica/w/finecobank-banca-fineco-s.p.a.-capitale-sociale), companion notes (Accounts and Reports 2025) | High: count constant, treasury immaterial |
| UniCredit | 99,285.3 | 98,649.0 | Yahoo UCG.MI (65 days) | [Consob](https://www.consob.it/web/consob-and-its-activities/w/unicredit-spa-capitale-sociale-1), [UniCredit share information](https://www.unicreditgroup.eu/en/investors/equity-investors/share-information.html), nine weekly buyback releases (sum reconciles to 27,505,165) | High |
| Intesa Sanpaolo | 93,835.2 | 92,513.4 | Yahoo ISP.MI (65 days) | companion notes, [Intesa share history](https://group.intesasanpaolo.com/en/investor-relations/shares-dividends/number-shares-historical-figures), weekly buyback releases | High (issued) / Medium (ex-treasury: residual non-buyback treasury unknown, employee-plan purchase split approximated) |

### Inferences
- Main residual uncertainty for all five is the single unofficial price source (three dates per stock cross-checked exactly against Borsa Italiana; no discrepancy found, so price error risk is low).

### Gaps
- Official Borsa Italiana/Euronext daily history was not obtained; a second full 65-day price series (e.g. Stooq, Investing.com) was not retrieved (blocked/unavailable per companion notes).
