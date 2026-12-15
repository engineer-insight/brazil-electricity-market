# IPC-Varejista | Como mudou a composição do mercado?

**Felipe Figueiró · Índice de Performance das Comercializadoras Varejistas de Energia · Desenvolvido desde 2025**  
[Painel de março de 2026 · PDF](./2026-03_IPC_Varejista_Felipe_Figueiro.pdf) · [English](./README.md) · [Mercado livre de energia](../README.pt-BR.md)

Em março de 2026, a quantidade de cargas permaneceu praticamente estável frente a fevereiro, enquanto o volume de energia aumentou 12,28%. Na comparação anual, a quantidade de cargas cresceu mais que o volume de energia. O acompanhamento conjunto permite investigar mudanças na composição da carteira e no consumo.

**Base de dados.** Com dados da CCEE, organizei as cargas e a energia por comercializadora, submercado e estado. Cruzei a pontuação do IPC com o fator de alavancagem e o volume de energia de cada agente. O gráfico de dispersão permite comparar empresas que ocupam posições próximas no ranking, mas atendem carteiras de tamanhos diferentes.

[![Painel do IPC com ranking, dispersão, mapa e evolução das 38.963 cargas em março de 2026](./figures/ipc-2026-03-p1.png)](./figures/ipc-2026-03-p1.png)

*Março de 2026, p. 1. A base desta edição ainda excluía as migrações simplificadas via API.* [Abrir o PDF original](./2026-03_IPC_Varejista_Felipe_Figueiro.pdf). O indicador de 14,83 do painel e a razão calculada com os totais agregados são discutidos nos cálculos complementares abaixo.

## O que os indicadores mostram em março de 2026

| Indicador | Março de 2026 | Frente a fevereiro de 2026 | Frente a março de 2025 |
| :--- | ---: | ---: | ---: |
| Comercializadoras na base | 120 | — | — |
| Cargas | 38.963 | +0,04% | +33,44% |
| Energia em MW médios (MW-m) | 2.616,402 | +12,28% | +26,20% |

**A densidade energética das carteiras mudou.** Pelas taxas de crescimento anuais publicadas, a energia média por carga caiu aproximadamente 5,4% frente a março de 2025. Na comparação com fevereiro de 2026, a média subiu cerca de 12,2%. As duas leituras se complementam.

O agregado de março equivale a aproximadamente **14,9 cargas para cada MW médio**, ou **49,0 MWh por carga** em um mês de referência de 730 horas. Esse número ajuda a dimensionar a energia associada à base de atendimento. É preciso considerar também a margem por MWh e o custo de aquisição e atendimento para avaliar a rentabilidade.

<details>
<summary>Cálculos complementares e diferença entre indicadores</summary>

- Variação anual da energia média por carga: (1,2620 ÷ 1,3344 − 1) × 100 ≈ −5,4%.
- Variação mensal da energia média por carga: (1,1228 ÷ 1,0004 − 1) × 100 ≈ +12,2%.
- Cargas por MW médio: 38.963 ÷ 2.616,402 ≈ 14,89.
- MWh por carga em um mês padronizado: (2.616,402 × 730) ÷ 38.963 ≈ 49,0. A referência de 730 horas permite padronizar a leitura entre meses e não é o número de horas de março.

O painel original mostra 14,83 no KPI de cargas por MW-m. Para a razão agregada desta página, utilizei o total de energia divulgado junto à análise de março e o total de cargas do painel. Os valores são próximos, mas a diferença precisa ser conciliada com a base e o filtro originais. O painel permanece inalterado.

</details>

A variação do consumo médio por carga pode decorrer de sazonalidade, mudanças no perfil de clientes ou movimentações da carteira. A diferença líquida de cargas entre dois meses também não mede diretamente aquisição e perda brutas de clientes. Seriam necessários registros individuais para distinguir esses efeitos.

## O mercado sob diferentes recortes

No [painel de março](./2026-03_IPC_Varejista_Felipe_Figueiro.pdf), a evolução do mercado desde janeiro de 2024 aparece junto com:

- Dispersão relacionando a pontuação IPC, o fator de alavancagem do indicador e a dimensão energética de cada agente.
- Ranking de desempenho segundo o índice autoral.
- Distribuição de cargas e energia por submercado, além da distribuição territorial da energia por UF.
- Evolução do número de contratos por MW médio das cinco comercializadoras destacadas no gráfico e movimentação de cargas por agente.

### Onde os varejistas disputam as mesmas cargas?

Estudo a participação de grupos ligados a distribuidoras em suas próprias áreas de concessão e a concentração local pelo índice de Herfindahl-Hirschman (HHI). Uma pergunta é se o avanço dos varejistas em uma região se distribui entre vários agentes ou se concentra em um único concorrente. O mapa público mostra a distribuição da energia por estado. A análise por concessão requer um recorte mais detalhado.

O painel de março apresenta **8.009 cargas no Sul e 5.592 no Nordeste** na base convencional. Esses totais dimensionam os submercados. Para identificar os concorrentes de um varejista menor, é preciso comparar a presença dos agentes dentro da mesma área de concessão e acompanhar a evolução das participações ao longo do tempo.

**Concorrência local.** O ganho de participação em número de cargas pode vir acompanhado de uma queda no consumo médio por carga. A comparação com o volume de energia e a posição dos demais agentes ajuda a dimensionar a operação necessária em cada região.

[Aplicação do IPC à expansão comercial](https://github.com/engineer-insight/energy-decision-support/blob/main/cases/retail-intelligence.pt-BR.md)

## Evolução da cobertura · Junho de 2026

Ampliei a cobertura da análise para incluir a camada de migração simplificada por API. O total consolidado chegou a 47.847 cargas e a camada API registrou consumo médio por carga de 29,80 MWh, ante 43,07 MWh no procedimento convencional. Essa evolução do IPC permite investigar as necessidades operacionais da expansão varejista.

[Análise de junho e implicações para a viabilidade dos produtos](./2026-06-api.pt-BR.md) · [Boletim original](./2026-06_Evolucao_Varejo_API_Felipe_Figueiro.pdf)

## Fontes e cobertura

- Felipe Figueiró. [IPC-Varejista · Índice Comercializadoras, março de 2026](./2026-03_IPC_Varejista_Felipe_Figueiro.pdf). Painel original, 2 p., e análise autoral publicada junto ao material. Os números da tabela são os divulgados pelo autor. As variações de consumo médio por carga foram calculadas para esta página.
- CCEE · [VAREJISTA_CONSUMIDOR](https://dadosabertos.ccee.org.br/dataset/varejista_consumidor). Dados sobre cargas representadas por varejistas. O catálogo consultado em 15/12/2026 informa a exclusão de consumidores que migraram via procedimento simplificado/API. A edição de março sinaliza essa limitação. Assim, os indicadores se referem ao universo observado na base histórica e não ao total de todas as migrações. As estimativas de quantidade desse procedimento não foram incorporadas aos totais.
- [Currículo Lattes de Felipe Figueiró](https://lattes.cnpq.br/5377588541788563), projeto de desenvolvimento IPC-Varejista, desde 2025.

O IPC é um índice independente. A publicação reúne resultados do painel e razões calculadas a partir dos agregados divulgados. Os pesos, as regras de pontuação e a implementação do índice composto permanecem proprietários. O ranking não demonstra solvência, lucro, satisfação dos clientes ou qualidade de serviço.

[Como citar](../CITATION.md) · [Direitos autorais](../COPYRIGHT.md)
