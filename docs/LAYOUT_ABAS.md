# Layout das 5 abas — especificação profissional

Tema: `tema/tema_lorenzo_qlik.json` · Autor: Lorenzo Gabriel Almeida Silva
Grade Qlik: filtros no topo (Planta, Área, Ano-Mês, Tipo de Ordem), KPIs em linha, gráficos abaixo, tabela de detalhe no rodapé. Seleção associativa em todas as abas; drill Planta → Área → Equipamento.

## 1. Visão Executiva
- Filtros: Planta, Área, Ano, Tipo de Ordem
- KPIs: Total de Ordens (650), Backlog (56), Custo Total (R$ 7,54 mi), Horas de Parada (2.223 h), MTTR (7,7 h), % Corretiva (43%)
- Gráficos: barras custo por área; linha ordens/mês; rosca tipo de ordem
- Tabela: top 5 equipamentos por parada

## 2. Confiabilidade
- Filtros: Equipamento, Área, Tipo de Falha
- KPIs: MTBF, MTTR, Nº de Falhas, Disponibilidade aprox.
- Gráficos: barras top 10 parada/equipamento; linha falhas/mês; dispersão MTBF × MTTR por equipamento
- Tabela: equipamento × falhas × MTBF × MTTR × parada × custo (formatação condicional)

## 3. Custos
- Filtros: Planta, Equipe, Tipo de Ordem
- KPIs: Custo Total, Custo Médio/Ordem, % Custo Corretiva, Custo/Hora Parada
- Gráficos: barras horizontais top 10 custo; empilhado custo mensal por área; treemap custo por área/equipamento
- Tabela: custo por equipe e tipo de ordem

## 4. Backlog e Priorização
- Filtros: Status, Prioridade, Equipe
- KPIs: Backlog, Backlog Crítico, Idade Média, Backlog >30 dias, Aguardando Material
- Gráficos: barras backlog por status/prioridade; histograma idade
- Tabela acionável: ordem, equipamento, prioridade, abertura, idade, status — ordenada por idade

## 5. Pareto de Paradas
- Filtros: Tipo de Falha, Área
- KPI: % parada dos 3 principais tipos de falha
- Gráfico combinado: barras horas por tipo de falha + linha % acumulado (80/20)
- Tabela: tipo de falha, ocorrências, horas, custo, % acumulado
- Insight: priorizar elétrica, sensor e lubrificação no plano preventivo
