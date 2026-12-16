# ![Brazilian electricity markets and retail competition | Felipe Figueiró](./assets/header-en.svg)

Retail electricity competition in Brazil · [ORCID](https://orcid.org/0009-0004-5838-2555)

[Português](./README.pt-BR.md) · **English** · [Research portfolio](https://github.com/engineer-insight) · [Citation guide](./CITATION.md)

How can electricity-market liberalization translate into effective competition, informed consumer choices and viable business models? This research area examines the Brazilian free contracting environment (ACL), retail commercialization and the interaction between regulatory design, market economics and consumer behavior.

## IPC-Varejista

Since 2025 I have been developing **IPC-Varejista**, an independent index of Brazilian electricity retailers based on CCEE data. The dashboard combines growth, customer-base scale, energy volume, portfolio density and relative competitive positioning.

In March 2026, the dataset covered **120 retail suppliers and 38,963 load units**. Against February, load counts increased 0.04% while energy volume rose 12.28%. This divergence guides investigation of shifts in consumption and portfolio composition.

[**Explore the March 2026 indicators and analysis**](./ipc-varejista/README.md) · [Original dashboard in Portuguese (PDF)](./ipc-varejista/2026-03_IPC_Varejista_Felipe_Figueiro.pdf) · [Indicator development and applications](https://github.com/engineer-insight/energy-decision-support/blob/main/cases/retail-intelligence.md).

In June 2026 I expanded IPC coverage to include loads registered via API. The consolidated dataset reached **47,847 load units**. Consumption averaged 29.80 MWh per load unit in the simplified group and 43.07 MWh in the conventional group. The change in coverage prevents a direct growth comparison between March and June totals. [June analysis, regulation and product viability](./ipc-varejista/2026-06-api.md) · [Original brief](./ipc-varejista/2026-06_Evolucao_Varejo_API_Felipe_Figueiro.pdf).

Earlier research informed [MegaWhat's 10 July 2025 coverage](https://megawhat.uol.com.br/mercado-livre/varejo-de-energia-no-mercado-livre-desacelera-mas-segue-em-crescimento/) of slowing retail market growth, regional differences and migration conditions at that stage of market liberalization.

## Published market evidence

[My market and portfolio analysis](https://axionnenergia.com/modelos/mercado-livre-bt) uses CCEE's monthly consumption dataset by contracting environment (`CONSUMO_MENSAL_AMBIENTE_COMERCIALIZACAO`).

| Period | Average ACL consumption (average GW) | Share of accounted consumption |
| :--- | ---: | ---: |
| 2024 | 28.39 | 39.3% |
| 2025 | 30.58 | 42.3% |
| January to March 2026 | 29.84 | 40.3% |

The 2026 period covers only the first quarter. Values are averages of monthly measurements in the published period, not annual forecasts.

In [Abertura do mercado livre: escala e perfis](https://www.jornaldocomercio.com/opiniao/2026/09/1261004-abertura-do-mercado-livre-escala-e-perfis.html), published by Jornal do Comércio on 1 September 2026, I examined the concession areas of two Rio Grande do Sul distribution utilities (RGE and CEEE): over **4.6 million consumer units** in the subgroups considered, including approximately **400,000 units in tariff subgroup B3**. Tariff classification is distinct from the number of eligible consumers or actual migrations. The analysis relates market scale to heterogeneous demand profiles, predictability and the suitability of offers.

## Applied research in electricity procurement

### Can customers compare two offers?

In [**A Jornada do Mercado Livre de Energia**](https://axionnenergia.com/leituras/mercado-livre), I trace Brazil’s market opening since 1995 and examine how regulation, consumption patterns and contract terms influence supplier choice. For retailers, I relate customer retention to acquisition and service costs and the role of metering and digital billing.

The [nine-section guide](https://axionnenergia.com/leituras/mercado-livre/ler) includes a [guided experience](https://axionnenergia.com/leituras/mercado-livre/jornada) with 12 household and small business scenarios. Readers who answer at least five of six review questions correctly can obtain a symbolic certificate of completion. [Explore the learning design](https://github.com/engineer-insight/energy-decision-support/blob/main/cases/electricity-market-learning.md). The guide and exercises are in Portuguese.

### What does the average settlement price hide for a retailer?

My newsletter [**Inteligência do Setor Elétrico**](./newsletter/README.md) examines exposure to Brazil’s electricity settlement price (PLD). Comparing the first 26 days of November 2026 with the same days in October, the Southeast/Central-West average rose by BRL 0.77/MWh. At 8 p.m., the increase was BRL 113.47/MWh.

[Compare hourly prices and the effect on a portfolio](./newsletter/README.md) · [Read the 26 November 2026 issue on LinkedIn (in Portuguese)](https://www.linkedin.com/pulse/outubro-fecha-com-pld-menor-novembro-tem-alta-das-17h-felipe-figueir%C3%B3-qpfjf)

[Projects by Felipe Figueiró](https://github.com/engineer-insight/energy-decision-support/blob/main/README.md) · [Regulatory submissions](https://github.com/engineer-insight/engineer-insight/blob/main/regulatory/README.md)

## Research agenda

| Theme | Analytical question |
| :--- | :--- |
| Market liberalization | How do eligibility, transition arrangements and consumer information affect market development? |
| Retail commercialization | How can products, contracts and service models address different consumer profiles? |
| Market intelligence | How can indicators support the analysis of market structure, competition and adoption? |
| Commercial and regulatory risk | How do market signals and regulatory arrangements affect exposure, contracting and decisions? |
| Digitalization and Open Energy | How might access to consumer information and interoperability enable comparison, migration and new services? |
| Flexibility and retail products | How can demand flexibility and distributed resources be reflected in economic and commercial decisions? |

## Public research and references

| Material | Scope |
| :--- | :--- |
| [Electricity-market liberalization: scale and consumer profiles](https://www.jornaldocomercio.com/opiniao/2026/09/1261004-abertura-do-mercado-livre-escala-e-perfis.html) | Public article, *Jornal do Comércio*, 2026 (Portuguese). |
| [IPC-Varejista · March 2026](./ipc-varejista/2026-03_IPC_Varejista_Felipe_Figueiro.pdf) | Original dashboard tracking retail competition and growth. [Indicator analysis](./ipc-varejista/README.md). |
| [IPC-Varejista · June 2026](./ipc-varejista/2026-06_Evolucao_Varejo_API_Felipe_Figueiro.pdf) | Expanded coverage of simplified migration, portfolio density and operational implications. |
| [Varejo de energia no mercado livre desacelera, mas segue em crescimento](https://megawhat.uol.com.br/mercado-livre/varejo-de-energia-no-mercado-livre-desacelera-mas-segue-em-crescimento/) | MegaWhat, 10 July 2025. Coverage of Felipe Figueiró's analysis of retail growth and competition. |
| [Free electricity market in low voltage](https://axionnenergia.com/modelos/mercado-livre-bt) | Public AXIONN educational and market material. |
| [Technical Note II · Tariff suitability](https://github.com/engineer-insight/brazil-time-of-use-tariffs/blob/main/publications/2026-12-09_Nota_Tecnica_II_Rev3.pdf) | Published technical research; consumer load-profile heterogeneity and tariff outcomes. |

## Connections to other research areas

- [Tariffs and low-voltage consumers](https://github.com/engineer-insight/brazil-time-of-use-tariffs): customer bills, consumption patterns and the price signals relevant to retail decisions.
- [Power-system operation and flexibility](https://github.com/engineer-insight/brazil-power-system-flexibility): the link between system conditions, flexibility and economic value.
- [Integrated research portfolio](https://github.com/engineer-insight/engineer-insight/blob/main/research/README.md).

## IPC-Varejista applications

The dashboards track changes in retail portfolios. In research and consulting, additional indicators of concentration and consumption per load unit help compare retailers within each distribution area and estimate the scale of service required for an offer.

[Lattes CV](https://lattes.cnpq.br/5377588541788563)

---

**Copyright © 2026 Felipe Figueiró. All rights reserved.** Academic citation with attribution is welcome.
[Copyright and permitted use](./COPYRIGHT.md).
