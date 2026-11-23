# Dati dimensionali peer group: sintesi

Excel NON compilato. Valori in €mln salvo diversa indicazione. FY2025 = 31/12/2025.
Tutti i dati vengono da bilanci 2025, comunicati e prezzi Yahoo Finance. I PDF con pagine e link sono nelle note in `research_notes/Dati dimensionali peer group banche/`.

## Tabella di sintesi

| # | Società | Ricavi = interessi + commissioni nette (civilistico) | Alternativa: margine di intermediazione / total income | Market cap media Q3 2025 | Market cap 30/09/2025 | Dipendenti 31/12/2025 | Affidabilità |
|---|---|---|---|---|---|---|---|
| 1 | Banca Mediolanum | 2.361 | 3.286 | 12.044 | 12.709 | 3.811 (4.042 in altra tabella) | Alta ricavi; media dip. |
| 2 | Banco BPM | 5.772 | 6.158 | 17.324 | 19.281 | 18.975 | Alta |
| 3 | UniCredit | 20.918 | 24.826 | 99.285 | 100.423 (98.650 senza az. proprie) | 72.110 (67.118 FTE) | Alta (azioni proprie ricostruite dai comunicati buyback) |
| 4 | Intesa Sanpaolo | 26.302 | 30.472 (al lordo di -5.306 di oneri assicurativi) | 93.835 | 99.950 (97.977 senza az. proprie) | 90.789 | Alta ricavi; media market cap |
| 5 | FinecoBank | 1.214 | 1.315 | 11.419 | 11.256 | 1.529 | Alta ricavi; media dip. |
| 6 | Gruppo MPS | 4.322 (4.447 riclassificato) | 4.439 | 11.595 | 22.910 | 22.079 | Media (Mediobanca solo da ottobre) |
| 7 | Poste Italiane | 13.121 (ricavi totali gestionali, **non confrontabili con le banche**; IFRS 13.588) | n.a. | 25.264 | 26.370 | 123.769 (120.886 FTE) | Alta ricavi; media market cap |
| 8 | Banco de Sabadell | 4.832 (6.221 con TSB) | 4.896 | 16.285 | 16.491 | 18.736 (14.117 senza TSB) | Media-alta |
| 9 | CaixaBank | 14.637 | 16.270 | 58.878 | 62.922 | 47.120 | Alta |
| 10 | Crédit Agricole S.A. | 24.307 (Gruppo: 33.902) | 28.079 (Gruppo: 39.558) | 49.479 | 50.963 | 83.045 (FTE) | Media-alta |
| 11 | KBC Group | 8.854 | 12.200 | 40.328 | 40.231 (senza az. proprie) | 39.803 (37.490 FTE) | Alta |
| 12 | EFG International | 1.182 (CHF 1.108) | 1.781 | 5.202 | 5.154 | 3.225 (FTE) | Media |
| 13 | Julius Baer | 2.603 (CHF 2.439) | 4.013 | 12.381 | 12.032 | 7.390 (FTE) | Media-alta |
| 14 | **BPER Banca (target)** | 6.190 | 6.405 | 15.839 | 18.535 | 22.259 | Alta ricavi e dipendenti (verificati sul bilancio consolidato PDF); Sondrio consolidata solo da luglio 2025 |

## BPER: verificato sul bilancio consolidato 2025 (PDF scaricato)

File: "BPER_BILANCIO CONSOLIDATO AL 31.12.2025_PDF.pdf" (676 pagine).
- Conto economico consolidato (PDF p. 267): voce 30 margine di interesse 3.808.519 €mila, voce 60 commissioni nette 2.381.301 €mila, voce 120 margine di intermediazione 6.405.381 €mila. Somma voci 30 + 60 = 6.189,8 €mln: coincide con la tabella.
- Dipendenti (PDF p. 61 e nota integrativa PDF p. 405, tabella 12.2.1): **22.259 numero puntuale al 31/12/2025** (19.508 nel 2024). Esclude 28 persone in aspettativa e 307 di "altro personale". Coincide con la tabella.
- Il bilancio riporta anche i dati riclassificati: margine di interesse 3.815,2 €mln.
- Un FTE di gruppo non compare: resta non trovato.

## Cosa manca

- Le medie Q3 2025 sono ora complete per tutte le 14 società (media delle chiusure giornaliere × azioni emesse, 65-66 giorni di borsa). Quelle al netto delle azioni proprie sono nelle note `mktcap_media_q3_2025_gruppo*.md`.
- FTE non trovato per Sabadell, CaixaBank, BPER.

## Punti che cambiano i numeri

1. **Market cap, periodo.** L'Excel dice "Q3 2025", gli appunti della lezione dicono "Q3 2026, media luglio-settembre". Ho usato la **media giornaliera di luglio-settembre 2025**, come hai scelto. Se serve il 2026, va rifatta.
2. **Ricavi, definizione.** Ho usato interessi + commissioni nette dal conto economico civilistico (voci 30 + 60), perché è la formula dell'Excel e vale per tutti. Il "margine di intermediazione" (voce 120) è più alto: include trading e altro, e per Mediolanum è gonfiato dalle unit-linked.
3. **Poste e le due svizzere** non sono banche pure. Per Poste i ricavi non sono confrontabili. Per EFG e Julius Baer la somma interessi + commissioni vale circa il 65% dei ricavi operativi.
4. **MPS.** La media Q3 (11.595) è molto più bassa del 30/09 (22.910), perché le azioni nuove di Mediobanca sono state emesse il 15 e il 29 settembre. Ricavi e dipendenti includono Mediobanca solo per il quarto trimestre.
5. **BPER.** Le azioni sono salite durante il trimestre per l'offerta su Banca Popolare di Sondrio, quindi la media Q3 (15.839) è più bassa del 30/09 (18.535).
6. **Dipendenti.** Dove possibile ho usato l'headcount. EFG, Julius Baer e Crédit Agricole S.A. hanno solo l'FTE. Gli agenti non sono inclusi (Mediolanum 6.798 Family Banker, Fineco 3.076 consulenti).
7. **Cambio CHF/EUR** (BCE): 0,93703 per i ricavi 2025 (media), giornaliero per la market cap.
8. **Sabadell.** TSB era ancora posseduta al 30/09/2025 e poi venduta ad aprile 2026. Il dato civilistico la tratta come attività cessata.

## Affidabilità, in breve

- **Alta:** ricavi dai bilanci consolidati 2025 e dipendenti da bilancio o dichiarazione di sostenibilità.
- **Media-alta:** market cap, calcolate come prezzo di chiusura Yahoo Finance × azioni. Il prezzo viene da una sola fonte e le azioni proprie al 30/09 sono spesso stimate.
- **Da confermare a mano:** azioni UniCredit (il sito blocca i download automatici), Mediolanum (dipendenti 3.811 contro 4.042).
