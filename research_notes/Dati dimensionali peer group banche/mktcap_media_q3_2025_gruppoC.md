# Average market capitalisation Q3 2025 (1 Jul - 30 Sep 2025): Banco de Sabadell, CaixaBank, Crédit Agricole S.A., KBC Group

Method (applied identically to all four): arithmetic mean of RAW daily closes (Yahoo Finance chart API, `indicators.quote[0].close`, EUR, not the adjusted series) over all trading days 2025-07-01 to 2025-09-30, multiplied by the share count valid in the quarter. Primary figure = mean close x ISSUED shares; ex-treasury figure given where treasury data were found. Prepared 2026-11-23. The note file `ue_sabadell_caixa_ca_kbc.md` did not exist at the time of the work, so no share counts were taken from it.

## Summary table (for the peer-group table)

### Takeaway
Q3 2025 average market cap (issued shares, EUR m): Sabadell about 16,285; CaixaBank about 58,878; Crédit Agricole S.A. about 49,479; KBC about 40,328. Each used 66 trading days. Mean close was Sabadell 3.1800, CaixaBank 8.3095, Crédit Agricole 16.3073 and KBC 96.5845 EUR. Ex-treasury figures are lower for CaixaBank and KBC (the treasury shares are material) and approximate for Sabadell and Crédit Agricole.

### Cited Findings
| Company | Mean raw close EUR | Trading days | Share count used (issued) | Avg mkt cap EUR m, issued (PRIMARY) | Avg mkt cap EUR m, ex-treasury | 30/09/2025 close | 30/09/2025 point mkt cap EUR m (issued) | Reliability |
|---|---|---|---|---|---|---|---|---|
| Banco de Sabadell (SAB.MC) | 3.18003 | 66 | 5,288,229,262 to 5 Aug 2025 inclusive (26 trading days), 5,023,677,732 from 6 Aug (40 days); day-weighted | **16,285** (16,273 if the new count applies from 5 Aug; 15,975 if 5,023,677,732 is applied to the whole quarter) | approx 15,892 (mean close x 4,997,397,194; treasury at 10 Oct 2025, see caveats) | 3.300 | 16,578 (5,023,677,732 shares); ex-treasury approx 16,491 | Medium |
| CaixaBank (CABK.MC) | 8.30952 | 66 | 7,085,565,456 (constant through the quarter) | **58,878** | approx 58,595 (mean close x 7,051.5m, the average of the 30/06 and 30/09 outstanding counts); 58,445 if the 30/09 count of 7,033.505m is used | 8.946 | 63,387 (company-reported, issued); 62,922 ex-treasury (company-reported) | High |
| Crédit Agricole S.A. (ACA.PA) | 16.30727 | 66 | 3,025,902,350 until 27 Aug (42 trading days), 3,048,788,541 from 28 Aug; day-weighted | **49,479** (49,717 if 3,048,788,541 is applied to the whole quarter) | approx 49,525 (mean close x Q3 average shares excl. treasury of 3,037m) | 16.720 | 50,976 (3,048,788,541 shares); 50,963 using 3,048m ex-treasury | Medium-High |
| KBC Group (KBC.BR) | 96.58455 | 66 | 417,544,151 (constant through the quarter) | **40,328** | 38,302 (396,563,298 shares, treasury 20,980,853) | 101.450 | 42,360 (issued); 40,231 ex-treasury | High (shares) / Medium-High (prices) |

Monthly means of raw close (EUR), Jul / Aug / Sep (days 23 / 21 / 22): Sabadell 2.9501 / 3.3310 / 3.2763; CaixaBank 7.6510 / 8.6182 / 8.7033; Crédit Agricole 16.1167 / 16.5198 / 16.3036; KBC 89.3991 / 100.4919 / 100.3668. Source of all prices: Yahoo Finance chart API, queried 2025-07-01 to 2025-09-30:
- [SAB.MC](https://query1.finance.yahoo.com/v8/finance/chart/SAB.MC?period1=1751328000&period2=1759363200&interval=1d&events=div,split)
- [CABK.MC](https://query1.finance.yahoo.com/v8/finance/chart/CABK.MC?period1=1751328000&period2=1759363200&interval=1d&events=div,split)
- [ACA.PA](https://query1.finance.yahoo.com/v8/finance/chart/ACA.PA?period1=1751328000&period2=1759363200&interval=1d&events=div,split)
- [KBC.BR](https://query1.finance.yahoo.com/v8/finance/chart/KBC.BR?period1=1751328000&period2=1759363200&interval=1d&events=div,split)

Month-end cross-check (issued shares at each month-end date, average of the three month-end market caps, EUR m; daily-average primary figure in brackets):
- Sabadell: 31/07 17,139 (old count 5,288.2m, pre-cancellation), 29/08 16,302, 30/09 16,578, average 16,673 (+2.4% vs primary 16,285)
- CaixaBank: 58,456 / 60,440 / 63,387, average 60,761 (+3.2% vs 58,878)
- Crédit Agricole: 48,868 / 47,653 / 50,976, average 49,166 (-0.6% vs 49,479)
- KBC: 38,314 / 42,068 / 42,360, average 40,914 (+1.5% vs 40,328)
- Month-end sampling is biased for stocks that trended up (CaixaBank, Sabadell, KBC), so the daily average is the better estimate.

Validation of the price source: the CaixaBank 30/09/2025 close in Yahoo (8.946) equals the closing price in the company's own Q3 2025 report, which gives 8.946 and a market cap of EUR 62,922m ex-treasury and EUR 63,387m incl. treasury ([CaixaBank 3Q25 financial report, p.55](https://caixabank.com/deployedfiles/caixabank_com/Estaticos/PDFs/Accionistasinversores/Informacion_economico_financiera/IF_ENG_3T25.pdf)). Yahoo's chart `close` is not dividend-adjusted. The `adjclose` series was NOT used, and it would give lower means (for example Sabadell 2.63, KBC 91.33). Yahoo showed a dividend of EUR 0.07 for Sabadell in Q3 and no events for the other three.

### Inferences
- For a peer-group table, the issued-share figure is the "primary" one requested. For KBC and CaixaBank the ex-treasury figure is 5.0% and 0.5% lower, respectively, so the choice matters for KBC.
- All four tickers returned the same 66 trading days (23 in July, 21 in August, 22 in September), consistent with no exchange holidays in the quarter on BME, Euronext Paris and Euronext Brussels.

### Gaps
- Prices come from a single aggregator (Yahoo), cross-validated only on one data point (CaixaBank 30/09). No second daily price source was retrieved.
- The file `ue_sabadell_caixa_ca_kbc.md` was not found, so nothing was reconciled against it.

## Banco de Sabadell (SAB.MC)

### Takeaway
Issued shares fell from 5,288,229,262 to 5,023,677,732 when the board executed the capital reduction on 5 August 2025, so the Q3 count changed mid-quarter. A day-weighted issued-share average market cap is about EUR 16,285m (mean close EUR 3.1800, 66 days). The exact treasury count during Q3 was NOT FOUND; the nearest data point is 26,280,538 shares at 10 October 2025.

### Cited Findings
- On 5 August 2025 the board executed the capital reduction by cancelling 264,551,530 treasury shares bought in the EUR 755m buyback (programme ran 9 May to 1 August 2025). Capital after the reduction: EUR 627,959,716.50, represented by 5,023,677,732 shares of EUR 0.125 nominal — [BORME núm. 150, 8 Aug 2025, announcement 4745](https://www.boe.es/borme/dias/2025/08/08/pdfs/BORME-C-2025-4745.pdf)
- Shares before the cancellation = 5,023,677,732 + 264,551,530 = 5,288,229,262 (my arithmetic from the BORME figures). Press coverage dates the reduction announcement 6 August 2025 — [Ara, 6 Aug 2025](https://en.ara.cat/economy/sabadell-reduces-its-capital-by-33-million-after-redeeming-5-of-its-shares_25_5464710.html); the buyback completion was reported 5 August — [The Corner](https://thecorner.eu/companies/sabadell-completes-share-buyback-reaching-maximum-amount-of-e755-million/121430/)
- At 10 October 2025 Sabadell held 26,280,538 treasury shares (0.52% of capital) and had 4,997,397,194 shares excluding treasury, per Sabadell's communication to the CNMV as relayed in BBVA's 14 Oct 2025 filing — [BBVA OIR 14/10/2025](https://accionistaseinversores.bbva.com/wp-content/uploads/2025/10/20251014_OIR_ESP.pdf) (the PDF text extract confirms 26.280.538 and 4.997.397.194; the percentage and the sum 5,023,677,732 were read from a secondary summary, [ticker.app](https://www.ticker.app/lse/BVA/rns/2025-10-14/information-in-relation-to-the-vto-for-b-sabadell/3030D))
- Computed: day-weighted issued 16,285 EUR m (old count for the 26 trading days 1 Jul-5 Aug, new from 6 Aug); 16,273 if the new count applies from 5 Aug; mean close x 5,023,677,732 = 15,975; mean close x 5,288,229,262 = 16,817; mean close x 4,997,397,194 = 15,892. 30/09/2025: 3.300 x 5,023,677,732 = 16,578; x 4,997,397,194 = 16,491.

### Inferences
- The effective date of the cancellation in the market data is not exactly known (board decision 5 Aug; registration date not retrieved); the difference between the two switch dates is only EUR 12m.
- Economically, the 264.5m shares were treasury shares during the buyback period, so the market-relevant (ex-treasury) count in July was already near 5.0bn; the 15,892-15,975 range is the better "economic" average, while 16,285 is the literal issued-share figure.
- Ex-treasury figure uses the 10 Oct 2025 treasury level for the whole quarter, an approximation; the true treasury balance in Jul to Sep is unknown (it was larger in July during the buyback).

### Gaps
- Treasury shares at 30/09/2025 and the average in Q3: NOT FOUND (Sabadell 9M25 report/CNMV filing not retrieved; web search did not surface the figure).
- Exact registration date of the capital reduction in the Registro Mercantil: NOT FOUND.
- Reliability: Medium. Issued count is primary-source (BORME); the treasury count is from a later date and a secondary relay; share count changed in-quarter.

## CaixaBank (CABK.MC)

### Takeaway
Issued shares were constant at 7,085,565,456 throughout Q3 2025, giving an average market cap of about EUR 58,878m (mean close EUR 8.3095, 66 days). Ex-treasury approx EUR 58,595m. Reliability High.

### Cited Findings
- Share capital history 2025: 7,174,937,846 shares; reduced by 89,372,390 on 13-05-2025 to 7,085,565,456; reduced again by 61,044,767 on 05-12-2025 to 7,024,520,689. No change between 13 May and 5 Dec 2025, hence none in Q3 — [CaixaBank, share capital page](https://www.caixabank.com/inversoresinstitucionales/laaccioncaixabank/capitalsocial_es.html); December reduction also in [BORME 2025-12-01](https://www.boe.es/borme/dias/2025/12/01/pdfs/BORME-C-2025-6533.pdf)
- At 30 Sep 2025: shares outstanding excluding treasury 7,033,505 thousand; including treasury 7,085,565 thousand; market cap EUR 62,922m excluding and EUR 63,387m including treasury; close EUR 8.946 — [CaixaBank 3Q25 financial report p.55](https://caixabank.com/deployedfiles/caixabank_com/Estaticos/PDFs/Accionistasinversores/Informacion_economico_financiera/IF_ENG_3T25.pdf)
- Shares outstanding net of treasury: 7,069m at 2Q25 and 7,034m at 3Q25 (the buyback VI launched 16 June 2025 was under way) — same report, p.66
- Implied treasury at 30/09/2025 = 7,085,565 - 7,033,505 = about 52.06m shares (my arithmetic).
- Computed: mean close x 7,085,565,456 = 58,878; x average of 30/06 and 30/09 outstanding (7,051.5m) = 58,595; x 7,033.505m = 58,445.

### Inferences
- Treasury rose over Q3 because of the ongoing buyback, so the true ex-treasury average lies between 58,445 and the 30/06-based 58,745 (8.3095 x 7,069m); 58,595 is a midpoint approximation.

### Gaps
- Daily treasury balance: NOT FOUND (only quarter-end counts used).

## Crédit Agricole S.A. (ACA.PA)

### Takeaway
Issued shares rose from 3,025,902,350 to 3,048,788,541 on 28 August 2025 (employee capital increase, 22,886,191 new shares). Day-weighted issued average market cap is about EUR 49,479m (mean close EUR 16.3073, 66 days). The exact treasury count at 30/09 is NOT FOUND; the group reports 3,048m shares excluding treasury at period end and 3,037m average in Q3.

### Cited Findings
- On 28 Aug 2025 the employee capital increase created 22,886,191 shares, bringing the total to 3,048,788,541 — [Euronext/Crédit Agricole S.A. press release 28 Aug 2025](https://live.euronext.com/en/products/equities/company-news/2025-08-28-credit-agricole-sa-2025-capital-increase-reserved) (figures as quoted in search results; the page itself did not render when fetched, and [GlobeNewswire](https://www.globenewswire.com/news-release/2025/08/28/3140980/0/en/Credit-Agricole-Sa-2025-CAPITAL-INCREASE-RESERVED-FOR-EMPLOYEES.html) returned HTTP 403)
- After the Board cancelled 22,886,191 shares bought back in October 2025 on 13 Nov 2025, capital was EUR 9,077,707,050 = 3,025,902,350 shares, with 583,317 treasury shares at 13 Nov 2025 — [Euronext, 14 Nov 2025](https://live.euronext.com/en/products/equities/company-news/2025-11-14-credit-agricole-sa-credit-agricole-sa-announces-reduction) (via search summary). This equals the pre-increase count, which supports 3,025,902,350 for 1 Jul to 27 Aug.
- Q3 2025 press release, Appendix 3: average shares in issue excluding treasury Q3-25 = 3,037m; total shares in issue excluding treasury at 30/09/25 = 3,048m (rounded to millions) — [Crédit Agricole S.A. Q3 2025 press release, p.32](https://www.credit-agricole.com/en/pdfPreview/208016)
- Computed: day-weighted issued (3,025,902,350 for the 42 trading days 1 Jul-27 Aug, 3,048,788,541 for 24 days from 28 Aug) = 49,479; whole quarter at 3,048,788,541 = 49,717; mean close x 3,037m (ex-treasury average) = 49,525. 30/09/2025: 16.720 x 3,048,788,541 = 50,976.

### Inferences
- Treasury shares are small (liquidity contract only; implied below about 1m at 30/09), so issued and ex-treasury figures are within about 0.1%. Note the October 2025 buyback started after the quarter and does not affect Q3.

### Gaps
- Exact treasury share count at 30/09/2025: NOT FOUND (only the rounded 3,048m ex-treasury figure; the 583,317 figure is for 13 Nov 2025).
- Date of the dividend/capital change effect: delivery on 28 Aug 2025 used as the switch date.
- Reliability: Medium-High (share counts from company releases, one via search summary rather than a rendered page).

## KBC Group (KBC.BR)

### Takeaway
Issued shares were constant at 417,544,151 for the whole of Q3 2025 (the staff capital increase took place on 19 Dec 2025). Average market cap EUR 40,328m issued; EUR 38,302m excluding 20,980,853 treasury shares. Reliability High for shares.

### Cited Findings
- Ordinary shares 417,544,151 at 30-09-2025 and 31-12-2024; treasury shares 20,980,853 at 30-09-2025; the treasury shares almost entirely come from the 2023-24 buyback — [KBC Group Quarterly Report 3Q2025, p.36](https://ml-eu.globenewswire.com/Resource/Download/d9ce9c02-fd32-4f87-99e0-e3beb4b5f712)
- The only 2025 change in share count was the staff capital increase of 19-12-2025 (+118,632 to 417,662,783) — [KBC, number of shares](https://www.kbc.com/en/investor-relations/shareholder-information/number-of-shares.html); [Euronext, 19 Dec 2025](https://live.euronext.com/en/products/equities/company-news/2025-12-19-kbc-group-results-capital-increase-kbc-group-nv-employees)
- The 2023-24 buyback repurchased 20,980,823 shares for EUR 1.3bn and ended 31 July 2024; those shares were not cancelled (still counted as issued) — [KBC share buy-back page](https://www.kbc.com/en/share-buy-back)
- Computed: 96.58455 x 417,544,151 = 40,328; x 396,563,298 = 38,302. 30/09/2025: 101.45 x 417,544,151 = 42,360; ex-treasury 40,231.

### Inferences
- Treasury shares are 5.0% of issued, so the ex-treasury figure is materially lower; state clearly which basis a peer table uses.

### Gaps
- The quarterly report prints 396,563,328 shares entitled to dividend, which is 30 above 417,544,151 - 20,980,853 = 396,563,298 (a minor inconsistency in the source, likely rounding/typo; effect on market cap is below EUR 0.003m). I used 396,563,298.
- Price data not independently cross-checked against Euronext Brussels.
