**🚛 Inteligência Logística & Transporte Rodoviário de Cargas (ANTT)**

**Acesso ao Dashboard Interativo**
<iframe title="Análise de Dados — Transporte Rodoviário de Cargas (ANTT)" width="600" height="373.5" src="https://app.powerbi.com/view?r=eyJrIjoiN2M1OWVlOTUtMjE1Zi00ZjBlLWIzMzUtYzFmOWYwZTExNzgzIiwidCI6IjY1OWNlMmI4LTA3MTQtNDE5OC04YzM4LWRjOWI2MGFhYmI1NyJ9" frameborder="0" allowFullScreen="true"></iframe>

**📋 Sobre o Projeto**

Este projeto consiste em uma solução completa de Business Intelligence (BI) desenvolvida no Microsoft Power BI para análise estratégica do setor de Transporte Rodoviário de Cargas no Brasil. O dashboard consolida milhões de registros referentes à emissão de Vale-Pedágio Obrigatório (VPO), Código Identificador da Operação de Transporte (CIOT), perfil dos transportadores inscritos no RNTRC e características da frota nacional.

O objetivo principal é transformar dados brutos regulatórios e operacionais em insights acionáveis para tomada de decisão logística, análise de mercado, gestão de riscos e identificação de oportunidades comerciais no setor de transportes.

**🎯 Principais Insights de Negócio**

Abaixo estão os principais destaques e descobertas extraídos da análise cruzada das 5 páginas do relatório:

**Dominância das Empresas de Transporte (ETC) no Volume Financeiro:**

Embora os Transportadores Autônomos (TAC) representem a maior fatia em número de cadastros ativos, as ETCs concentram 69,43% de todas as emissões de VPO e movimentam R$ 12,35 Bilhões (mais de 81% do valor financeiro total de R$ 15,24 Bilhões), demonstrando maior ticket médio e frequência operacional.

**Sazonalidade e Aquecimento no 2º Semestre:**

A emissão de Vale-Pedágio apresenta uma curva ascendente consistente a partir de maio, atingindo seu pico máximo em outubro, impulsionado pelo escoamento de safras e preparação do varejo para o final do ano, seguido por uma retração natural em novembro e dezembro.

**Disparidade Tecnológica e Envelhecimento da Frota (TAC vs. ETC):**

Enquanto a frota das ETCs possui uma idade média moderna de 9,42 anos (ano médio de fabricação 2017), a frota dos TACs apresenta uma idade média crítica de 22,31 anos (ano médio 2004). Isso evidencia uma forte oportunidade para linhas de crédito, renovação de frota e maior demanda por peças e manutenção no segmento autônomo.

**Forte Concentração Intraestadual e Regional:**

Dos 5,6 milhões de CIOTs emitidos em 328 mil rotas, observa-se uma altíssima densidade de operações dentro dos próprios estados de origem (ex.: Bahia com 114,8 mil operações internas, Goiás com 104,9 mil e Espírito Santo com 45,6 mil), refletindo a força da logística de distribuição regional e abastecimento local.

**Composição da Frota Nacional:**

A frota analisada totaliza 2,9 milhões de veículos, dividida entre 60,57% de veículos de tração (1,75 Mi) e 39,43% de implementos rodoviários (1,14 Mi), com forte concentração geográfica na região Centro-Sul do país.

**📊 Estrutura das Páginas do Dashboard**

O relatório foi arquitetado em 5 páginas interativas, permitindo uma navegação fluida da visão macro (executiva) para a visão micro (operacional e geográfica):

1. Visão Executiva

Painel gerencial de alto nível com os principais KPIs do setor.

KPIs Principais: 47,3 Mi de VPOs emitidos | R$ 15,24 Bi em valor total | 2,88 Mi de veículos na frota | 916,96 Mil transportadores ativos no último mês.

Análises: Proporção entre Tração (60,57%) e Implemento (39,43%), evolução mensal por categoria e ranking de frota por Unidade Federativa (UF), liderado por um estado com 713 mil veículos.

2. Análise de Vale-Pedágio (VPO)

Foco na movimentação financeira, ticket médio e participação de mercado por categoria de transportador.

KPIs Principais: Ticket médio de R$ 322,27 por VPO e média de 6,04 VPOs por veículo.

Análises: Matriz detalhada comparando ETC (32,8 Mi VPOs), TAC (12,9 Mi VPOs) e CTC (721 mil VPOs), além da evolução do valor médio mensal e share de participação.

3. Perfil dos Transportadores (RNTRC)

Análise cadastral, regularidade fiscal/regulatória e histórico mensal dos operadores.

KPIs Principais: 916,96 Mil transportadores | 3,02 Mi de veículos históricos | Idade média geral de 14,73 anos.

Análises: Tabela nominal com status no RNTRC (Ativo vs. Pendente) e situação de validade, acompanhada da distribuição por categoria (destaque para 636,63 mil transportadores na categoria principal).

4. CIOT e Inteligência Geográfica

Mapeamento de fluxos logísticos, malha rodoviária e origem/destino das cargas.

KPIs Principais: 5,6 Mi de CIOTs | 328 Mil rotas mapeadas | 5 Mil municípios de origem abrangendo todas as UFs.

Análises: Matriz Origem x Destino (UF x UF) e rankings de emissão por Estado (líder com 1,088 Mi) e por Município (líder com 74 Mil).

5. Perfil e Idade da Frota

Raio-X técnico dos veículos que circulam nas rodovias brasileiras.

KPIs Principais: 2,9 Mi de veículos | Ano médio de fabricação: 2012 | 11 categorias de carroceria mapeadas.

Análises: Mapa de calor geográfico, distribuição por tipo de carroceria (top 3 concentram quase 60% da frota), estratificação por faixa etária (1,05 Mi na faixa mais recente contra 440 mil na mais antiga) e comparativo de idade média por tipo de transportador.

**🛠️ Tecnologias e Técnicas Utilizadas**

Microsoft Power BI Desktop: Modelagem dimensional (Star Schema), criação de medidas complexas em DAX (cálculos de médias ponderadas, participações percentuais, inteligência de tempo e KPIs dinâmicos) e design de interface (UI/UX) com navegação por botões e tooltips personalizados.

Python e Power Query (ETL): Limpeza, tratamento de valores nulos/não informados, padronização de categorias (ETC, TAC, CTC) e tipagem de dados volumosos.

Visualização de Dados: Uso estratégico de matrizes térmicas, gráficos de rosca para proporção, linhas para séries temporais e mapas geográficos integrados ao Azure Maps.
