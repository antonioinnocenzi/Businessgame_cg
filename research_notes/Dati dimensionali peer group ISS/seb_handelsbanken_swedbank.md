# FY2025 size metrics: SEB, Handelsbanken, Swedbank (peer group, EUR m)

Method (all three banks): ECB EUR/SEK annual average 2025 = 11.0663058823529 (P&L conversion) [ECB annual](https://data-api.ecb.europa.eu/service/data/EXR/A.SEK.EUR.SP00.A?startPeriod=2024&endPeriod=2025&format=csvdata). Market caps: Yahoo Finance chart API raw daily `quote.close`, 1 Jul-30 Sep 2025, 66 trading days for every ticker; each day converted with the ECB daily EUR/SEK rate [ECB daily](https://data-api.ecb.europa.eu/service/data/EXR/D.SEK.EUR.SP00.A?startPeriod=2025-07-01&endPeriod=2025-09-30&format=csvdata) (66 obs; Q3 simple average 11.1205; 30/09/2025 = 11.0565). Using the Q3 average rate instead changes results by <0.05%. Yahoo chart URL pattern: https://query1.finance.yahoo.com/v8/finance/chart/SEB-A.ST?period1=1751328000&period2=1759276800&interval=1d (same for SEB-C.ST, SHB-A.ST, SHB-B.ST, SWED-A.ST).
IMPORTANT source caveat: the P&L / employee / treasury sources below are the banks' FY2025 year-end reports/highlights published as PDF by Cision (primary company releases), NOT the audited annual report PDFs (I could not retrieve a direct annual report PDF link; SEB/SHB IR pages hide the link, Swedbank link returned "Error"). Figures are the same group totals but may be unaudited in these releases.

## 1. Revenues (NII + net fees), FY2025, SEK m and EUR m (rate 11.0663)

### Takeaway
SEB NII+fees = SEK 67,788m (EUR 6,125.6m); Handelsbanken SEK 54,405m (EUR 4,916.3m); Swedbank SEK 60,320m (EUR 5,450.8m). Group total operating income: SEB SEK 76,939m (EUR 6,952.5m), SHB SEK 56,796m (EUR 5,132.3m), Swedbank SEK 68,736m (EUR 6,211.3m).

### Cited Findings
- SEB group: NII SEK 41,297m (EUR 3,731.8m); net fee and commission income SEK 26,491m (EUR 2,393.8m); net financial income 9,090; net other income 60; total operating income SEK 76,939m (EUR 6,952.5m). FY2024 comparatives: 45,931 / 24,103 / 81,887 (2024 NII restated). Source: condensed income statement, PDF p.20 — [SEB Q4/Annual accounts 2025](https://mb.cision.com/Main/4324/4299566/3904945.pdf)
- Handelsbanken group (continuing operations): NII SEK 42,542m (EUR 3,844.3m); net fee and commission income SEK 11,863m (EUR 1,072.0m); net gains on financial transactions 1,692; other income 699; total income SEK 56,796m (EUR 5,132.3m). FY2024: 46,841 / 11,726 / 62,345. Source: "Summary income statement", PDF p.4 — [Highlights of Handelsbanken's Annual Report 2025](https://mb.cision.com/Main/3555/4302127/3914948.pdf)
- Swedbank group: NII SEK 44,000m (EUR 3,976.0m); net commission income SEK 16,320m (EUR 1,474.7m); net gains/losses on financial items 3,227; other income 5,189; total income SEK 68,736m (EUR 6,211.3m). FY2024: 49,267 / 16,716 / 74,104. Source: Financial overview, PDF p.5 (also p.2) — [Swedbank Full-year report 2025](https://mb.cision.com/Main/67/4299468/3904840.pdf)
- One-offs: SEB goodwill impairment SEK 416m (SEB Card Norway) booked as item affecting comparability, below total income (PDF p.8, same SEB PDF). Handelsbanken: Finland operations treated as discontinued/held for sale, so all figures above are continuing operations (PDF p.4-5, p.6, SHB PDF). Swedbank: VAT reimbursements of SEK 1,539m reduce expenses, Q4 gain on Estonian property sale (PDF p.5-6, Swedbank PDF); no major revenue-line one-off identified.

### Inferences
- Revenue line choice matters: SEB's fee income is far larger (SEK 26.5bn) than SHB's (11.9bn) because of SEB's life/asset-management and investment-banking business.

### Gaps
- Direct audited annual report PDFs/pages not retrieved (see caveat above). Reliability: High for the numbers as printed in the company releases; Medium as "audited statement" citation.

## 2. Average market cap Q3 2025 (1 Jul-30 Sep 2025), EUR m

### Takeaway
Issued-share basis, all classes at own listed price where one exists: SEB EUR 32,058m (30/09: 33,975m); SHB EUR 21,973m (30/09: 22,199m); Swedbank EUR 27,004m (30/09: 28,995m).

### Cited Findings
- Mean raw close Q3 2025 (66 days, SEK): SEB-A 174.46 (C: 175.65); SHB-A 122.04 (B: 198.45); SWED-A 265.20. Close on 30/09/2025: SEB-A 183.90, SEB-C 183.80, SHB-A 122.40, SHB-B 210.00, SWED-A 283.20. Source: Yahoo Finance chart API (URLs above).
- SEB shares: 2,042,697,474 issued from 22 Apr 2025 (after cancellation of 57,138,831 A shares), of which 2,018,544,966 A; C = 24,152,508 (my derivation by subtraction). No change in issued shares during Q3 [SEB press release 22 Apr 2025](https://sebgroup.com/siteassets/documents/press/cision/documents/2025/20250422-sebs-share-capital-and-number-of-shares-en-gb-0-3576369-5035878.pdf). Year-end 2025 issued 2,042,697,474, own Class A shares 81,121,103, outstanding 1,961,576,371 (PDF p.6, [SEB PDF](https://mb.cision.com/Main/4324/4299566/3904945.pdf)). SEB-C has its own Yahoo price (barely different from A, ~1% of capital), so A and C priced separately.
- SEB results: avg mkt cap issued = SEK 356.4bn = EUR 32,058m (all at A price: 32,056m); 30/09 = SEK 375.65bn = EUR 33,975m. Ex-treasury using year-end own shares (81.1m, A price) = EUR 30,783m avg; 30/09 EUR 32,626m. Own-share count at 30/09 NOT FOUND (SEB bought back shares during Q3/Q4: approximation).
- Handelsbanken shares: 1,980,028,494 total = 1,944,777,165 A + 35,251,329 B; share capital SEK 3,069m, unchanged since 2019 (so no change in Q3 2025). Source for class split: Handelsbanken IR "about the share" page (https://www.handelsbanken.com/en/investor-relations/the-share/about-the-share; only seen via search-result summary, page returned 404/403 on direct fetch); total confirmed in the year-end report PDF p.21 (outstanding shares 1,980,028,494 = no repurchased/own shares) [SHB PDF](https://mb.cision.com/Main/3555/4302127/3914948.pdf). SHB B shares trade at a large premium to A (30/09: B 210.00 vs A 122.40), so B priced at own price (SHB-B.ST).
- SHB results: avg mkt cap = SEK 244.3bn = EUR 21,973m (if all shares at A price: 21,731m); 30/09 = SEK 245.44bn = EUR 22,199m, matching the bank's own reported market cap SEK 245bn at 30/09/2025 (PDF p.21, same SHB PDF), which validates class split and prices. Ex-treasury = issued (no own shares per p.21).
- Swedbank shares: 1,132,005,722 issued, all listed as SWED A (no C share count shown); own shares 7,780,212 at 31/12/2025 (6,686,779 at 31/12/2024); outstanding 1,124,225,510. 30/09/2025 own-share count NOT FOUND [Swedbank share repurchases page](https://www.swedbank.com/investor-relations/the-share/share-repurchases.html). No change in issued shares in Q3.
- Swedbank results: avg mkt cap issued = SEK 300.2bn = EUR 27,004m; 30/09 = EUR 28,995m; ex-treasury (year-end own shares) = EUR 26,818m avg, 30/09 EUR 28,796m.

### Inferences
- Treasury adjustments are small (SHB 0, SWED ~0.7%) except SEB (~4%, because capital-purpose buybacks): use "issued" for consistency unless the user wants ex-treasury.

### Gaps
- Own-share counts at 30/09/2025 (SEB, Swedbank) not found; year-end counts used as proxy. SHB class split not verified on a fetched company page (only via search summary plus consistency checks). SEB C-share count derived, not stated.

## 3. Employees at 31/12/2025 and countries

### Takeaway
SEB 18,662 FTE (year-end, Q4); Handelsbanken 11,600 employees (year-end; average 11,715; basis not stated, continuing ops); Swedbank 17,300 full-time employees (segment table). No headcount figure found for SEB or Swedbank.

### Cited Findings
- SEB: "number of full-time equivalents decreased to 18,662 (18,804)" for Q4 2025, PDF p.8 [SEB PDF](https://mb.cision.com/Main/4324/4299566/3904945.pdf). Headcount NOT FOUND.
- Handelsbanken: "The number of employees at the end of the period was 11,600 (11,976)"; average 11,715 (12,224), PDF p.7 [SHB PDF](https://mb.cision.com/Main/3555/4302127/3914948.pdf). FTE vs headcount not specified.
- Swedbank: "Full-time employees" Group 17,300 (2024: 17,209), Note 4 operating segments, PDF p.24 (2024 comparative p.25) [Swedbank PDF](https://mb.cision.com/Main/67/4299468/3904840.pdf). Period-end vs average not stated in the extracted table.
- Countries: SEB distribution by country (PDF p.10): Sweden, Norway, Denmark, Finland, Germany, Estonia, Latvia, Lithuania, United Kingdom, plus international network (other countries; SEB states presence in 20+ countries in its [22 Apr 2025 release](https://sebgroup.com/siteassets/documents/press/cision/documents/2025/20250422-sebs-share-capital-and-number-of-shares-en-gb-0-3576369-5035878.pdf)). Handelsbanken: Sweden, Norway, Denmark, UK, Netherlands (home markets; Finland being divested/discontinued) plus branches abroad (SHB PDF p.2-3). Swedbank: Sweden, Estonia, Latvia, Lithuania (home markets), plus small presence/lending in Norway, Denmark, Finland, USA, China (Swedbank PDF p.7-8).

### Inferences
- Geographic classification: all three are domestic (Sweden) + EU (Nordic/Baltic/Germany/NL) + extra-EU (UK and Norway for SEB and SHB; Norway/USA/China for Swedbank), so "domestic+EU+extra-EU" for all three. Swedbank's extra-EU presence is the smallest (Norway, USA, China are minor/lending-only): user to confirm classification.

### Gaps
- Headcount (as opposed to FTE) for SEB and Swedbank; SHB employee-definition; list of Swedbank/SHB branches outside home markets from annual report.

## Manual checks for the user
1. Open the audited annual reports (SEB: sebgroup.com/annualreport; SHB: handelsbanken.com/ir; Swedbank: swedbank.com/investor-relations annual reports) and confirm income statement lines and employee definitions (FTE vs headcount).
2. Confirm SHB A/B share counts on handelsbanken.com share page; confirm SEB C-share count (24,152,508 derived).
3. Confirm own shares at 30/09/2025 for SEB and Swedbank if ex-treasury values are used.
