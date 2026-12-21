# Medidas Mestras e Dimensões

Crie cada item em **Itens Mestres** do Qlik Sense, com o nome e a expressão abaixo.

## Dimensões mestras
| Nome | Campo/Expressão |
|---|---|
| Equipamento | `equipamento` |
| Área | `area` |
| Planta | `planta` |
| Tipo de Ordem | `tipo_ordem` |
| Tipo de Falha | `tipo_falha` |
| Prioridade | `prioridade` |
| Status | `status` |
| Ano-Mês | `ano_mes` |
| Equipe | `equipe` |
| Área → Equipamento (drill-down) | `area` depois `equipamento` |

## Medidas mestras
| Nome | Expressão | Formato |
|---|---|---|
| Total de Ordens | `Count(ordem_id)` | inteiro |
| Ordens Abertas (Backlog) | `Sum(flag_aberta)` | inteiro |
| Ordens Concluídas | `Sum(flag_concluida)` | inteiro |
| Custo Total | `Sum(custo_brl)` | R$ |
| Horas de Parada | `Sum(horas_parada)` | 0,0 h |
| Custo Médio por Ordem | `Avg(custo_brl)` | R$ |
| % Corretiva | `Sum(flag_corretiva) / Count(ordem_id)` | % |
| % Preventiva | `Sum(flag_preventiva) / Count(ordem_id)` | % |
| MTTR (h) | `Avg({<tipo_ordem={'Corretiva'}, status={'Concluída'}>} horas_reparo)` | 0,0 h |
| Nº de Falhas | `Sum({<tipo_ordem={'Corretiva'}>} flag_corretiva)` | inteiro |
| MTBF (dias) | `(Max(data_abertura) - Min(data_abertura)) / Sum({<tipo_ordem={'Corretiva'}>} flag_corretiva)` | 0,0 |
| Dias Médios de Execução | `Avg(dias_execucao)` | 0,0 |
| Backlog Alta Prioridade | `Sum({<prioridade={'Alta'}>} flag_aberta)` | inteiro |
| Aguardando Material | `Count({<status={'Aguardando material'}>} ordem_id)` | inteiro |

### Sobre MTBF e MTTR
- **MTTR** (Mean Time To Repair): tempo médio de reparo das corretivas concluídas.
- **MTBF** (Mean Time Between Failures): aqui simplificado como período analisado ÷ nº de falhas. Em ambiente real, usa-se horas de operação do equipamento; vale explicar essa simplificação na entrevista — mostra maturidade.
- Agrupando por `equipamento`, as duas medidas mostram quais ativos são menos confiáveis.

## Pastas do dashboard (especificação)

### 1. Visão Executiva
- KPIs: Total de Ordens, Backlog, Custo Total, Horas de Parada, MTBF, MTTR, % Corretiva
- Gráfico de barras: custo por área
- Linha: ordens por ano-mês (abertas x concluídas)
- Filtros: planta, área, tipo de ordem, ano

### 2. Confiabilidade
- Tabela: equipamento × MTBF × MTTR × nº de falhas × horas de parada
- Barras: horas de parada por equipamento (top 10)
- Linha: falhas corretivas por mês

### 3. Custos
- Barras horizontais: top 10 equipamentos por custo
- Pizza/rosca: custo por tipo de ordem
- Barras empilhadas: custo mensal por área
- Tabela: custo por equipe

### 4. Backlog e Priorização
- KPIs: Backlog, Backlog Alta Prioridade, Aguardando Material
- Barras: backlog por status e por prioridade
- Tabela de ordens abertas (ordem, equipamento, prioridade, data de abertura, status)

### 5. Pareto de Paradas
- Barras + linha acumulada: horas de parada por tipo de falha com % acumulado
  - Expressão da linha: `Rangesum(Above(Sum(horas_parada),0,RowNo())) / Sum(Total horas_parada)`
- Insight esperado: poucos tipos de falha concentram a maior parte do downtime
