# Bitcoin Valuation & On-Chain Analytics (R) 

A project on the fundamental valuation of Bitcoin (BTC) in the R language (as of 03/02/2026). Implemented on the basis of replication and extension of the research methodology *Lanre Ige, Michael Gotimer (2019)*.

## Implemented models

- **Market Sizing:** Market share assessment (comparison with international trade of $35 trillion and gold reserves).
- **NVT & NVRV Ratios:** Assessment of the ratio of capitalization to transaction volume and realized value.
- **NVHR Ratio:** Modeling the cost of security based on hashrate.
- **Active Addresses & Network Laws:** Price models according to the laws of Metcalfe ($N^2$) and Odlyzhko ($N\log N$).
- **Cost of Mining:** Calculation of the cost of mining 1 BTC (takes into account the complexity, energy efficiency of ASICs and light tariffs according to FRED).
- **Equation of Exchange ($MV = PQ$):** Calculation of the internal value through the coin circulation rate.

## Стек и Источники

- **Stack:** R (`tidyverse`, `httr`, `jsonlite`, `ggplot2`, `patchwork`, `slider`).
- **Data:** Santiment API, Blockchain.com, ASICMiner Value, FRED St. Louis.

## Brief results (02.03.2026)

- **Market Price BTC:** `~$68,793`
- **Cost of Mining:** **$74,438 – $148,865** *(BTC is trading at a discount to mining costs)*.
- **Valuation based on Gold Benchmark (5–10% penetration):** **$90,000 – $179,000**.
- **NVT / Metcalfe:** They show the fundamental corridor in the area $68,000–$72,000.
