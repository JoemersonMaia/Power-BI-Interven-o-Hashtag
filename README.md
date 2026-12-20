# Intensivão de Power BI – Hashtag Treinamentos

Quatro dashboards que fiz durante o **Intensivão de Power BI** da [Hashtag Treinamentos](https://www.hashtagtreinamentos.com/eventos/intensivao-de-power-bi), entre 14 e 17 de dezembro de 2026. Cada um parte de uma base em Excel e cobre uma área diferente de uma empresa.

| # | Dashboard | Principais recursos |
|---|---|---|
| 1 | [Vendas](#1-vendas) | Power Query, gráfico combinado, mapa |
| 2 | [Produção](#2-produção) | CALCULATE, KPIs industriais, medidores |
| 3 | [RH – Painel das Áreas](#3-rh--painel-das-áreas) | metas, mapa de calor, filtros por ano |
| 4 | [Financeiro](#4-financeiro) | cascata, texto dinâmico, visuais personalizados |

---

## 1. Vendas

![Dashboard de Vendas](imagens/1-vendas.jpg)

Mostra faturamento e quantidade vendida de junho de 2017 a agosto de 2019.

- **Números principais:** faturamento total de **$64,17 Mi**; o produto mais vendido foi o **DVD M360 Preto**.
- **Faturamento por marca:** a Contoso lidera com $19,6 Mi, seguida pela Litware ($16,8 Mi) e pela Proseware ($11,6 Mi).
- **Visuais:** gráfico de colunas e linhas por ano e mês, barras por marca e mapa de bolhas por continente.
- **Tratamento:** limpeza da base no Power Query, separação de país e continente e criação da coluna de faturamento.
- **DAX:** `SUM`, `COUNTROWS` e `FILTER`. O produto mais vendido sai de um filtro *N superior*.

## 2. Produção

![Dashboard de Produção](imagens/2-producao.jpg)

Acompanha a produção de uma fábrica de janeiro de 2021 a janeiro de 2022.

- **Indicadores:** 3.084.251 peças aprovadas, 21.076 rejeitadas, 30.956 horas produtivas e 8.890 horas paradas.
- **Disponibilidade: 77,69%.** É a parte das horas totais em que a fábrica estava produzindo.
- **Qualidade: 99,32%.** É a parte das peças produzidas que foi aprovada.
- **Filtros:** operador e mês.

```DAX
Horas Produtivas =
CALCULATE ( SUM ( BaseProducao[Total Horas] ), BaseProducao[Ocorrência] = BLANK () )

Horas Paradas =
CALCULATE ( SUM ( BaseProducao[Total Horas] ), BaseProducao[Ocorrência] <> BLANK () )

Disponibilidade = DIVIDE ( [Horas Produtivas], [Horas Produtivas] + [Horas Paradas] )

Qualidade = DIVIDE ( [Total Aprovado], [Total Aprovado] + [Total Rejeitado] )
```

## 3. RH – Painel das Áreas

![Painel das Áreas – RH](imagens/3-rh.jpg)

Um placar para a diretoria comparar as cinco áreas da empresa com as metas de turnover e o orçamento de hora extra.

- **Visão geral (2025):** turnover da empresa de **15,6%** (meta de 15,2%), 1,4 p.p. abaixo de 2024. Três de cinco áreas estão fora da meta de turnover e uma passou do orçamento de hora extra.
- **Placar por área:** número de pessoas, tendência, turnover × meta, hora extra × orçamento, faltas por pessoa, nota e situação ("Na meta" / "Fora da meta").
- **Mapa de calor:** hora extra mês a mês como % do orçamento. Acima de 100% quer dizer que a área estourou o orçamento. Logística fica acima do orçamento quase o ano todo.
- **Filtros:** botões de ano (2022 a 2026) e cidade.

## 4. Financeiro

![Dashboard Financeiro](imagens/4-financeiro.jpg)

Resultado financeiro do ano, mês a mês e por banco.

- **Indicadores:** receita de **R$ 94,60 Mi**, despesas de R$ 44,86 Mi, impostos de R$ 14,19 Mi e lucro de **R$ 35,55 Mi**, com margem de **37,58%**.
- **Lucro por mês:** gráfico de cascata com as altas, as quedas e o total do ano.
- **Filtro por banco:** logos clicáveis feitos com o visual *Image Grid*.
- **Faixa de municípios:** visual *Scroller* com a margem e a variação de cada cidade.
- **Frase dinâmica:** texto que se atualiza com os filtros. No total foram 2.725 transações, 1.200 via PIX (44,04%).
- **DAX:** comparação com o ano anterior usando `SAMEPERIODLASTYEAR`.

---

## Como abrir

1. Instale o [Power BI Desktop](https://powerbi.microsoft.com/desktop/).
2. Abra o arquivo `.pbix` do dashboard.
3. Se os dados não carregarem, vá em **Transformar dados → Configurações da fonte de dados** e aponte para o arquivo `.xlsx` correspondente.

O filtro de bancos do dashboard financeiro precisa de internet para mostrar os logos.

## Ferramentas

Power BI Desktop · Power Query · DAX · Excel · PowerPoint (planos de fundo)

## Créditos

Bases de dados e aulas: **Intensivão de Power BI** da [Hashtag Treinamentos](https://www.hashtagtreinamentos.com/). Este repositório é um registro pessoal de estudos e não tem vínculo oficial com a Hashtag.

---

[LinkedIn](https://linkedin.com/in/SEU-PERFIL)
