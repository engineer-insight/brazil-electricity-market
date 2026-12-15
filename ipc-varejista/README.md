# IPC-Varejista | How is the retail electricity market changing?

**Felipe Figueiró · Retail electricity supplier performance index · In development since 2025**  
[March 2026 dashboard in Portuguese · PDF](./2026-03_IPC_Varejista_Felipe_Figueiro.pdf) · [Português](./README.pt-BR.md) · [Brazilian electricity markets](../README.md)

In March 2026, the number of load units was almost unchanged from February, while average energy volume rose by 12.28%. The year-on-year growth rates also differed across the two measures. Tracking both helps investigate portfolio composition and consumption patterns.

**Data sources.** I grouped CCEE load and energy data by retailer, market region and state. I plotted IPC scores against the leverage factor and energy volume for each supplier. The scatter plot helps distinguish retailers with similar rankings and different portfolio sizes.

[![March 2026 IPC dashboard with rankings, scatter plot, map and a series covering 38,963 load units](./figures/ipc-2026-03-p1.png)](./figures/ipc-2026-03-p1.png)

*March 2026, p. 1 (in Portuguese). This edition excludes simplified API registrations.* [Open original PDF](./2026-03_IPC_Varejista_Felipe_Figueiro.pdf). The supplementary calculations below address the difference between the displayed KPI of 14.83 and the ratio calculated from the totals.

## Published indicators for March 2026

| Indicator | March 2026 | Versus February 2026 | Versus March 2025 |
| :--- | ---: | ---: | ---: |
| Retail suppliers covered | 120 | — | — |
| Load units | 38,963 | +0.04% | +33.44% |
| Average power (MWavg) | 2,616.402 | +12.28% | +26.20% |

**Average energy volume per load unit changed.** The published annual growth rates imply a decline in average power per load unit of about 5.4% from March 2025. The comparison with February 2026 implies an increase of about 12.2%. Taken together, these help explain the market's changing composition.

The March aggregate gives about **14.9 load units per average MW**, or **49.0 MWh per load unit** using a standard reference month of 730 hours. This helps estimate the energy associated with a customer service base. Assessing profitability requires additional evidence on margin per MWh and customer acquisition and servicing costs.

<details>
<summary>Supplementary calculations and reconciliation</summary>

- Year-on-year change in average power per load unit: (1.2620 ÷ 1.3344 − 1) × 100 ≈ −5.4%.
- Month-on-month change in average power per load unit: (1.1228 ÷ 1.0004 − 1) × 100 ≈ +12.2%.
- Load units per average MW: 38,963 ÷ 2,616.402 ≈ 14.89.
- MWh per load unit in a standard month: (2,616.402 × 730) ÷ 38,963 ≈ 49.0. The 730-hour reference standardises the comparison across months and is not March's actual month length.

The original dashboard displays 14.83 for its load-units-per-average-MW KPI. The aggregate ratio on this page uses the energy total in the accompanying March commentary and the dashboard's load count. The small difference requires reconciliation against the original dataset and filter. The original dashboard has been preserved.

</details>

Seasonality, customer-mix shifts and changes in portfolio membership can all affect consumption per load unit. Net changes in load counts cannot establish gross customer acquisition or loss. Separating these effects requires individual records.

## Comparing market segments and participants

The [March dashboard](./2026-03_IPC_Varejista_Felipe_Figueiro.pdf) tracks market growth since January 2024 alongside:

- A scatter plot comparing each supplier's IPC score, the indicator's leverage factor and its average power volume.
- A ranking based on the independently developed composite index.
- Load-unit counts and average power by electricity submarket, together with the spatial distribution of average power by state.
- Contracts per average MW over time for the five highlighted suppliers and changes in load counts by supplier.

### Where do retailers compete for the same customers?

I study the market shares of distribution-affiliated retailers in their own service areas and local concentration using the Herfindahl–Hirschman Index (HHI). One question is whether growth in a region is spread across multiple retailers or concentrated in one competitor. The published map shows energy by state. Service-area analysis requires more detailed data.

The March dashboard shows **8,009 load units in the South and 5,592 in the Northeast** under the conventional registration procedure. These totals indicate regional scale. Identifying a smaller retailer’s competitors requires comparing suppliers within the same service area and tracking their shares over time.

**Local competition.** A retailer can gain share by load count while average consumption per load unit falls. Comparing energy volumes and competitors’ positions helps estimate service requirements in each region.

[Using IPC to assess expansion opportunities](https://github.com/engineer-insight/energy-decision-support/blob/main/cases/retail-intelligence.md)

## Expanded coverage · June 2026

I expanded the analytical coverage to include simplified API-based migration. The consolidated dataset reached 47,847 load units, and average consumption in the API group was 29.80 MWh per load unit versus 43.07 MWh in the conventional group. This extension of IPC supports analysis of the operational implications of retail expansion.

[June analysis and product-viability implications](./2026-06-api.md) · [Original brief](./2026-06_Evolucao_Varejo_API_Felipe_Figueiro.pdf)

## Sources and coverage

- Felipe Figueiró. [IPC-Varejista · Índice Comercializadoras, March 2026](./2026-03_IPC_Varejista_Felipe_Figueiro.pdf). Original two-page dashboard and accompanying commentary published by the author. Table figures are as reported. Changes in average power per load unit were calculated for this page.
- CCEE · [VAREJISTA_CONSUMIDOR](https://dadosabertos.ccee.org.br/dataset/varejista_consumidor). Data on retail suppliers' represented load units. The catalogue accessed 15 December 2026 excludes consumers migrated through the simplified API procedure. The March edition notes that limitation. Indicators cover the population observed in the historical dataset, and estimates of simplified migrations have not been added to the totals.
- [Felipe Figueiró’s Lattes CV](https://lattes.cnpq.br/5377588541788563), IPC-Varejista development project, since 2025.

IPC is an independent index. This page presents its published dashboard and supplementary ratios calculated from the reported aggregates. Composite-index weights, scoring rules and implementation remain proprietary. A ranking score does not establish profitability, solvency, service quality or customer satisfaction.

[How to cite](../CITATION.md) · [Copyright](../COPYRIGHT.md)
