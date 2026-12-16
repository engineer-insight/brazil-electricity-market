# IPC-Varejista | How is the retail electricity market changing?

**Felipe Figueiró · Retail electricity supplier performance index · In development since 2025**  
[March 2026 dashboard in Portuguese | PDF](./2026-03_IPC_Varejista_Felipe_Figueiro.pdf) | [Português](./README.pt-BR.md) | [Brazilian electricity markets](../README.md)

Between March 2025 and March 2026, the number of conventionally registered loads grew by **33.44%** and average demand in MW rose by **26.20%**. Some service costs rise with the number of sites a retailer serves, even when consumption per site falls.

I grouped CCEE data by retailer, submarket and state. The scatter plot compares each supplier’s IPC score, leverage factor and energy volume. Two suppliers with similar scores can manage portfolios of very different sizes.

[![March 2026 IPC dashboard with rankings, scatter plot, map and a series covering 38,963 loads](./figures/ipc-2026-03-p1.png)](./figures/ipc-2026-03-p1.png)

*March 2026, p. 1 (in Portuguese). This edition excludes simplified API registrations.* [Open original PDF](./2026-03_IPC_Varejista_Felipe_Figueiro.pdf).

## Published indicators for March 2026

| Indicator | March 2026 | Versus February 2026 | Versus March 2025 |
| :--- | ---: | ---: | ---: |
| Retail suppliers covered | 120 | — | — |
| Registered loads | 38,963 | +0.04% | +33.44% |
| Average demand (MW) | 2,616.402 | +12.28% | +26.20% |

The dashboard reports the counts of loads and retailers and the annual growth rates. The average demand figure of 2,616.402 MW and the monthly changes come from my accompanying analysis.

Using those growth rates, I estimate that average demand per load **fell 5.4% year on year** and **rose 12.2% from February**. The choice of comparison period changes the picture.

**Loads per average MW.** The original dashboard reports **14.83**. Dividing the 38,963 loads by the 2,616.402 average MW in the accompanying analysis gives **14.89**. Explaining the difference requires checking the original data and filters. I have kept the dashboard as published and reported the ratio from the aggregate figures separately.

<details>
<summary>Calculations using the reported totals</summary>

- Year-on-year change in average demand per load = (1.2620 ÷ 1.3344 − 1) × 100 ≈ −5.4%.
- Month-on-month change = (1.1228 ÷ 1.0004 − 1) × 100 ≈ +12.2%.
- Loads per average MW = 38,963 ÷ 2,616.402 ≈ 14.89.
- Consumption per load in a 730-hour reference month = (2,616.402 × 730) ÷ 38,963 ≈ 49.0 MWh. I use a fixed number of hours for comparisons across months. March has 744 hours.

</details>

Seasonality, customer-mix shifts and changes in portfolio membership can all affect consumption per load. Net changes in load counts cannot establish gross customer acquisition or loss. Separating these effects requires individual records.

## Comparing market segments and participants

The [March dashboard](./2026-03_IPC_Varejista_Felipe_Figueiro.pdf) tracks the number of loads since January 2024. It also shows the number of contracts per average MW over time for five selected retailers. The map shows energy by state, while the submarket chart compares load counts with average demand in MW.

### Where do retailers compete for the same customers?

The dashboard shows **8,009 loads in the South and 5,592 in the Northeast**. These counts give a sense of each submarket’s size. To identify competitors within a distribution area, I need to know which loads each retailer serves in that area.

I track the market share of retailers affiliated with local distribution companies and measure concentration using the Herfindahl–Hirschman Index (HHI). When an affiliated retailer loses share, I examine how much the largest competitor gained and how much went to other suppliers.

[Using IPC to assess expansion opportunities](https://github.com/engineer-insight/energy-decision-support/blob/main/cases/retail-intelligence.md)

## Expanded coverage · June 2026

I included simplified API registrations in the June analysis. Of the 47,847 loads, 9,008 belonged to this group. Consumption averaged 29.80 MWh per load, compared with 43.07 MWh for conventional registrations. The change in coverage means the difference between the March and June totals cannot be used to measure market growth.

[June analysis and product-viability implications](./2026-06-api.md) · [Original brief](./2026-06_Evolucao_Varejo_API_Felipe_Figueiro.pdf)

## Sources and coverage

- Felipe Figueiró. [IPC-Varejista · Índice Comercializadoras, March 2026](./2026-03_IPC_Varejista_Felipe_Figueiro.pdf). Original two-page dashboard and accompanying commentary published by the author. Table figures are as reported. Changes in average power per load were calculated for this page.
- CCEE · [VAREJISTA_CONSUMIDOR](https://dadosabertos.ccee.org.br/dataset/varejista_consumidor). Data on retail suppliers' represented loads. The catalogue accessed 15 December 2026 excludes consumers migrated through the simplified API procedure. The March edition notes that limitation. Indicators cover the population observed in the historical dataset, and estimates of simplified migrations have not been added to the totals.
- [Felipe Figueiró’s Lattes CV](https://lattes.cnpq.br/5377588541788563), IPC-Varejista development project, since 2025.

IPC is an independent index. This page presents its published dashboard and supplementary ratios calculated from the reported aggregates. Composite-index weights, scoring rules and implementation remain proprietary. A ranking score does not establish profitability, solvency, service quality or customer satisfaction.

[How to cite](../CITATION.md) · [Copyright](../COPYRIGHT.md)
