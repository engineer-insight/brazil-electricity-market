# ![Mercado livre de energia e comercialização varejista | Felipe Figueiró](./assets/header-pt.svg)

**Felipe Figueiró** | Português | [English](./README.md) | [Perfil](https://github.com/engineer-insight/engineer-insight/blob/main/README.pt-BR.md) | [ORCID](https://orcid.org/0009-0004-5838-2555) | [Como citar](./CITATION.md)

Ao avaliar a entrada de uma comercializadora em uma região, procuro saber quem já disputa aquele mercado e quantas unidades seria preciso atender para alcançar o volume de energia pretendido. O consumo por unidade muda a conta do varejista.

## IPC-Varejista

Em 2025, comecei a comparar o crescimento das comercializadoras em número de cargas e em volume de energia, com dados da Câmara de Comercialização de Energia Elétrica (CCEE). Desse acompanhamento surgiu o **Índice de Performance das Comercializadoras Varejistas de Energia**.

### Dois estudos de referência

| Período analisado | O que encontrei | Publicação |
| :--- | :--- | :--- |
| [Março de 2026](./ipc-varejista/README.pt-BR.md) | A base convencional reunia **38.963 cargas de 120 varejistas**. Em um ano, o número de cargas cresceu 33,44% e o volume em MW médios, 26,20%. | [Painel e ranking](./ipc-varejista/2026-03_IPC_Varejista_Felipe_Figueiro.pdf) |
| [Junho de 2026](./ipc-varejista/2026-06-api.pt-BR.md) | Das **47.847 cargas**, 9.008 estavam registradas pelo procedimento simplificado via API. O consumo médio desse grupo foi de 29,80 MWh por carga, ante 43,07 MWh no convencional. | [Boletim](./ipc-varejista/2026-06_Evolucao_Varejo_API_Felipe_Figueiro.pdf) |

O [cadastro convencional da CCEE](https://dadosabertos.ccee.org.br/dataset/varejista_consumidor) exclui as migrações via API. Como o estudo de junho incorpora esse grupo, a diferença entre os totais das duas edições não mede o crescimento do mercado.

Pelas médias de junho, **1.445 cargas com o perfil observado na API** consumiriam aproximadamente o mesmo volume de energia que 1.000 cargas convencionais. São 44,5% mais unidades para medir, faturar e atender. [Quanto isso representa no custo de atendimento por MWh?](./ipc-varejista/2026-06-api.pt-BR.md)

### Onde vale a pena expandir?

Para escolher onde prospectar, comparo a participação de cada varejista na área da distribuidora com sua posição nacional. Para quem avalia uma aquisição, interessa saber quanto da carteira em estudo abriria acesso a novas regiões e quanto reforçaria a presença onde a empresa já atua.

[Aplicações em inteligência comercial e avaliações preliminares de aquisições](https://github.com/engineer-insight/energy-decision-support/blob/main/cases/retail-intelligence.pt-BR.md)

## Abertura do mercado e baixa tensão

No [estudo sobre mercado e carteira](https://axionnenergia.com/modelos/mercado-livre-bt), usei os [dados mensais da CCEE](https://dadosabertos.ccee.org.br/dataset/consumo_mensal_ambiente_comercializacao) para dimensionar o Ambiente de Contratação Livre (ACL). Os valores abrangem todo o ACL, inclusive consumidores que compram energia diretamente.

| Período | Consumo médio no ACL (GW médios) | Participação no consumo contabilizado |
| :--- | ---: | ---: |
| 2024 | 28,39 | 39,3% |
| 2025 | 30,58 | 42,3% |
| Janeiro a março de 2026 | 29,84 | 40,3% |

Usei a média das medições mensais de cada período. A última linha cobre apenas o primeiro trimestre.

Em [*Abertura do mercado livre: escala e perfis*](https://www.jornaldocomercio.com/opiniao/2026/09/1261004-abertura-do-mercado-livre-escala-e-perfis.html), artigo que publiquei no *Jornal do Comércio* em 01/09/2026, examinei as áreas da RGE e da CEEE no Rio Grande do Sul. Os subgrupos analisados somavam mais de 4,6 milhões de unidades consumidoras, das quais cerca de 400 mil estavam no B3. Para estimar a adesão a uma oferta, é preciso conhecer também o consumo dessas unidades e as condições de migração.

## Contratação e risco de preço

**Para o varejista.** Nos primeiros 26 dias de novembro de 2026, a média do Preço de Liquidação das Diferenças (PLD) no Sudeste/Centro-Oeste subiu R$ 0,77/MWh ante os mesmos dias de outubro. Às 20h, a alta foi de R$ 113,47/MWh. Na [newsletter Inteligência do Setor Elétrico](./newsletter/README.pt-BR.md), calculo o efeito para uma carteira com 1 MWh descoberto nesse horário a cada dia.

**Para o consumidor.** Em [A Jornada do Mercado Livre de Energia](https://axionnenergia.com/leituras/mercado-livre), mostro como comparar ofertas e identificar o que muda na fatura ao trocar de fornecedor. Além da [leitura em nove seções](https://axionnenergia.com/leituras/mercado-livre/ler), o leitor pode explorar [12 situações de uma casa ou de um pequeno negócio](https://axionnenergia.com/leituras/mercado-livre/jornada).

## Pesquisas e referências públicas

- [MegaWhat, 10/07/2025](https://megawhat.uol.com.br/mercado-livre/varejo-de-energia-no-mercado-livre-desacelera-mas-segue-em-crescimento/). Na reportagem de Natália Bezutti, comentei a desaceleração do crescimento do varejo até maio de 2025 e as diferenças entre submercados.
- [Edição de 26/11/2026 no LinkedIn](https://www.linkedin.com/pulse/outubro-fecha-com-pld-menor-novembro-tem-alta-das-17h-felipe-figueir%C3%B3-qpfjf). Comparação dos preços horários e perspectivas para dezembro à época da publicação.
- [Nota Técnica II sobre tarifas horárias](https://github.com/engineer-insight/brazil-time-of-use-tariffs/blob/main/publications/2026-12-09_Nota_Tecnica_II_Rev3.pdf). Como o horário do consumo altera o resultado tarifário.
- [Desenvolvimento da Jornada do Mercado Livre](https://github.com/engineer-insight/energy-decision-support/blob/main/cases/electricity-market-learning.pt-BR.md) · [Projetos e aplicações](https://github.com/engineer-insight/energy-decision-support/blob/main/README.pt-BR.md) · [Contribuições regulatórias](https://github.com/engineer-insight/engineer-insight/blob/main/regulatory/README.pt-BR.md)

[Tarifas e baixa tensão](https://github.com/engineer-insight/brazil-time-of-use-tariffs/blob/main/README.pt-BR.md) · [Operação e flexibilidade do SIN](https://github.com/engineer-insight/brazil-power-system-flexibility/blob/main/README.pt-BR.md) · [Índice de pesquisas](https://github.com/engineer-insight/engineer-insight/blob/main/research/README.pt-BR.md) · [Currículo Lattes](https://lattes.cnpq.br/5377588541788563)

---

**Copyright © 2026 Felipe Figueiró. Todos os direitos reservados.** Citações acadêmicas com atribuição são bem-vindas.
[Direitos autorais e condições de uso](./COPYRIGHT.md).
