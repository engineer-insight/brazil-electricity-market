# ![Brazilian electricity markets and retail competition | Felipe Figueiró](./assets/header-en.svg)

**Felipe Figueiró** | [Português](./README.pt-BR.md) | English | [Profile](https://github.com/engineer-insight) | [ORCID](https://orcid.org/0009-0004-5838-2555) | [How to cite](./CITATION.md)

When assessing whether an electricity retailer should enter a region, I look at who already competes there and how many sites the retailer would need to serve to reach its sales target. Consumption per site affects the cost of serving that portfolio.

## IPC-Varejista

In 2025, I began comparing how fast electricity retailers were growing in terms of both registered loads and energy sales. I used data from Brazil’s electricity trading chamber (CCEE) to develop **IPC-Varejista**, an independent index of retail supplier performance. Each registered load represents a site, so a customer with several locations can account for multiple loads.

### Selected studies

| Period | Findings | Publication in Portuguese |
| :--- | :--- | :--- |
| [March 2026](./ipc-varejista/README.md) | The conventional registration data covered **38,963 loads across 120 retailers**. Over the previous year, the number of loads grew by 33.44% and average demand in MW by 26.20%. | [Dashboard and rankings](./ipc-varejista/2026-03_IPC_Varejista_Felipe_Figueiro.pdf) |
| [June 2026](./ipc-varejista/2026-06-api.md) | Of **47,847 loads**, 9,008 used the simplified registration process via API. They averaged 29.80 MWh per load, compared with 43.07 MWh for conventional registrations. | [Market brief](./ipc-varejista/2026-06_Evolucao_Varejo_API_Felipe_Figueiro.pdf) |

[CCEE’s conventional dataset](https://dadosabertos.ccee.org.br/dataset/varejista_consumidor) excludes API registrations. I included both groups in the June study, so the difference between the two totals cannot be used to measure market growth.

At June’s average consumption levels, a retailer would need about **1,445 loads with the API group’s consumption profile** to match the volume sold to 1,000 conventional loads. That means 44.5% more sites to meter, bill and support. [What does that mean for the cost of service per MWh?](./ipc-varejista/2026-06-api.md)

### Where should a retailer expand?

I compare each retailer’s share of the local distribution area with its national share. When screening a potential acquisition, one question is how much of the target portfolio would give the buyer access to new regions and how much would expand its presence where it already operates.

[Competitive analysis and acquisition screening](https://github.com/engineer-insight/energy-decision-support/blob/main/cases/retail-intelligence.md)

## Retail choice for low-voltage customers

In my [market and portfolio study](https://axionnenergia.com/modelos/mercado-livre-bt), I used [CCEE’s monthly data](https://dadosabertos.ccee.org.br/dataset/consumo_mensal_ambiente_comercializacao) to measure the size of Brazil’s free contracting market (ACL). The figures cover the entire ACL, including consumers who buy electricity directly.

| Period | Average demand in the ACL (GW) | Share of consumption in CCEE settlement data |
| :--- | ---: | ---: |
| 2024 | 28.39 | 39.3% |
| 2025 | 30.58 | 42.3% |
| January to March 2026 | 29.84 | 40.3% |

I averaged the monthly figures for each period. The last row covers only the first quarter.

In [*Abertura do mercado livre: escala e perfis*](https://www.jornaldocomercio.com/opiniao/2026/09/1261004-abertura-do-mercado-livre-escala-e-perfis.html), published in *Jornal do Comércio* on 1 September 2026, I examined two distribution areas in Rio Grande do Sul, RGE and CEEE. Of the more than 4.6 million sites in the tariff groups I studied, about 400,000 belonged to subgroup B3. Estimating how many might switch suppliers also requires information on their consumption and the conditions for switching.

## Contracts and price exposure

**For retailers.** In the first 26 days of November 2026, the average settlement price (PLD) in Brazil’s Southeast/Central-West submarket rose by BRL 0.77/MWh compared with the same days in October. At 8 p.m., the increase was BRL 113.47/MWh. In my newsletter [Inteligência do Setor Elétrico](./newsletter/README.md), I calculate the effect on a retailer with a short position of 1 MWh at that hour each day.

**For consumers.** In [A Jornada do Mercado Livre de Energia](https://axionnenergia.com/leituras/mercado-livre), I show how to compare offers and identify which parts of a bill change when switching suppliers. The [nine-section guide](https://axionnenergia.com/leituras/mercado-livre/ler) comes with [12 scenarios for households and small businesses](https://axionnenergia.com/leituras/mercado-livre/jornada), both in Portuguese.

## Research and public references

- [MegaWhat, 10 July 2025](https://megawhat.uol.com.br/mercado-livre/varejo-de-energia-no-mercado-livre-desacelera-mas-segue-em-crescimento/). In an article by Natália Bezutti, I discussed the slowdown in retail market growth through May 2025 and differences across submarkets.
- [26 November 2026 newsletter on LinkedIn](https://www.linkedin.com/pulse/outubro-fecha-com-pld-menor-novembro-tem-alta-das-17h-felipe-figueir%C3%B3-qpfjf). Hourly prices and my outlook for December at the time of publication.
- [Technical Note II on time-of-use tariffs](https://github.com/engineer-insight/brazil-time-of-use-tariffs/blob/main/publications/2026-12-09_Nota_Tecnica_II_Rev3.pdf). How the timing of electricity use affects tariff costs.
- [Design of the learning guide](https://github.com/engineer-insight/energy-decision-support/blob/main/cases/electricity-market-learning.md) · [Projects and applications](https://github.com/engineer-insight/energy-decision-support/blob/main/README.md) · [Regulatory submissions](https://github.com/engineer-insight/engineer-insight/blob/main/regulatory/README.md)

[Tariffs and low-voltage customers](https://github.com/engineer-insight/brazil-time-of-use-tariffs) · [Power system operation and flexibility](https://github.com/engineer-insight/brazil-power-system-flexibility) · [Research index](https://github.com/engineer-insight/engineer-insight/blob/main/research/README.md) · [Lattes CV](https://lattes.cnpq.br/5377588541788563)

---

**Copyright © 2026 Felipe Figueiró. All rights reserved.** Academic citation with attribution is welcome.
[Copyright and permitted use](./COPYRIGHT.md).
