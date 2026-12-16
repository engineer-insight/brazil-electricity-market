# IPC-Varejista | Como mudou a composição do mercado?

**Felipe Figueiró · Índice de Performance das Comercializadoras Varejistas de Energia · Desenvolvido desde 2025**  
[Painel de março de 2026 | PDF](./2026-03_IPC_Varejista_Felipe_Figueiro.pdf) | [English](./README.md) | [Mercado livre de energia](../README.pt-BR.md)

De março de 2025 a março de 2026, o número de cargas cresceu **33,44%** e o volume em MW médios aumentou **26,20%** na base convencional. Para uma comercializadora, a diferença importa porque parte do custo de atendimento acompanha o número de unidades, mesmo quando cada uma consome menos.

Organizei os dados da CCEE por comercializadora, submercado e estado. No gráfico de dispersão, cruzei a pontuação do IPC com o fator de alavancagem e o volume de energia de cada agente. Duas empresas próximas no ranking podem administrar carteiras de portes bem diferentes.

[![Painel do IPC com ranking, dispersão, mapa e evolução das 38.963 cargas em março de 2026](./figures/ipc-2026-03-p1.png)](./figures/ipc-2026-03-p1.png)

*Março de 2026, p. 1. A base desta edição ainda excluía as migrações simplificadas via API.* [Abrir o PDF original](./2026-03_IPC_Varejista_Felipe_Figueiro.pdf).

## O que os indicadores mostram em março de 2026

| Indicador | Março de 2026 | Frente a fevereiro de 2026 | Frente a março de 2025 |
| :--- | ---: | ---: | ---: |
| Comercializadoras na base | 120 | — | — |
| Cargas | 38.963 | +0,04% | +33,44% |
| Energia em MW médios (MW-m) | 2.616,402 | +12,28% | +26,20% |

O painel mostra as quantidades de cargas e varejistas e as variações anuais. O volume de 2.616,402 MW médios e as variações mensais vêm da análise que acompanhou a publicação.

A partir dessas taxas, estimei que o consumo em MW médios por carga caiu **5,4% em um ano** e subiu **12,2% em relação a fevereiro**. O período de comparação muda a leitura do mercado.

**Cargas por MW médio.** O painel original registra **14,83**. A divisão das 38.963 cargas pelos 2.616,402 MW médios da análise resulta em **14,89**. Para explicar a diferença, preciso conferir a base e os filtros usados no cálculo original. Mantenho o painel como publicado e identifico separadamente a razão calculada com os totais.

<details>
<summary>Cálculos com os dados agregados</summary>

- Variação anual do consumo em MW médios por carga = (1,2620 ÷ 1,3344 − 1) × 100 ≈ −5,4%.
- Variação mensal = (1,1228 ÷ 1,0004 − 1) × 100 ≈ +12,2%.
- Cargas por MW médio = 38.963 ÷ 2.616,402 ≈ 14,89.
- Consumo por carga em um mês de referência de 730 horas = (2.616,402 × 730) ÷ 38.963 ≈ 49,0 MWh. Usei uma duração fixa para a comparação entre meses. Março tem 744 horas.

</details>

A variação do consumo médio por carga pode decorrer de sazonalidade, mudanças no perfil de clientes ou movimentações da carteira. A diferença líquida de cargas entre dois meses também não mede diretamente aquisição e perda brutas de clientes. Seriam necessários registros individuais para distinguir esses efeitos.

## O mercado sob diferentes recortes

O [painel de março](./2026-03_IPC_Varejista_Felipe_Figueiro.pdf) acompanha a evolução das cargas desde janeiro de 2024. Para as cinco empresas destacadas, traz também a série de contratos por MW médio. O mapa mostra o volume de energia por estado, enquanto o gráfico por submercado permite comparar o número de cargas e o volume em MW médios.

### Onde os varejistas disputam as mesmas cargas?

O painel mostra **8.009 cargas no Sul e 5.592 no Nordeste**. Esses totais ajudam a dimensionar cada submercado. Para identificar quem concorre numa área de concessão, preciso localizar as cargas de cada varejista dentro dessa área.

Em análises locais, acompanho a participação dos grupos ligados às distribuidoras e a concentração pelo índice de Herfindahl-Hirschman (HHI). Se um grupo perde participação, verifico quanto desse espaço ficou com o maior concorrente e quanto se distribuiu entre os demais.

[Aplicação do IPC à expansão comercial](https://github.com/engineer-insight/energy-decision-support/blob/main/cases/retail-intelligence.pt-BR.md)

## Evolução da cobertura · Junho de 2026

Na análise de junho, incorporei os registros do procedimento simplificado via API. Das 47.847 cargas, 9.008 pertenciam a esse grupo. O consumo médio foi de 29,80 MWh por carga, ante 43,07 MWh no convencional. Essa mudança de cobertura impede medir o crescimento do mercado pela diferença entre os totais publicados em março e junho.

[Análise de junho e implicações para a viabilidade dos produtos](./2026-06-api.pt-BR.md) · [Boletim original](./2026-06_Evolucao_Varejo_API_Felipe_Figueiro.pdf)

## Fontes e cobertura

- Felipe Figueiró. [IPC-Varejista · Índice Comercializadoras, março de 2026](./2026-03_IPC_Varejista_Felipe_Figueiro.pdf). Painel original, 2 p., e análise autoral publicada junto ao material. Os números da tabela são os divulgados pelo autor. As variações de consumo médio por carga foram calculadas para esta página.
- CCEE · [VAREJISTA_CONSUMIDOR](https://dadosabertos.ccee.org.br/dataset/varejista_consumidor). Dados sobre cargas representadas por varejistas. O catálogo consultado em 15/12/2026 informa a exclusão de consumidores que migraram via procedimento simplificado/API. A edição de março sinaliza essa limitação. Assim, os indicadores se referem ao universo observado na base histórica e não ao total de todas as migrações. As estimativas de quantidade desse procedimento não foram incorporadas aos totais.
- [Currículo Lattes de Felipe Figueiró](https://lattes.cnpq.br/5377588541788563), projeto de desenvolvimento IPC-Varejista, desde 2025.

O IPC é um índice independente. A publicação reúne resultados do painel e razões calculadas a partir dos agregados divulgados. Os pesos, as regras de pontuação e a implementação do índice composto permanecem proprietários. O ranking não demonstra solvência, lucro, satisfação dos clientes ou qualidade de serviço.

[Como citar](../CITATION.md) · [Direitos autorais](../COPYRIGHT.md)
