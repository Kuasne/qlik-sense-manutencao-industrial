# Master Items profissionais — Qlik Sense

Autor: **Lorenzo Gabriel Almeida Silva**

## Variáveis
| Variável | Definição | Uso |
|---|---|---|
| `vHoje` | `=Today()` | idade do backlog |
| `vAnoAtual` | `=Year(Today())` | comparativos |
| `vMetaCorretiva` | `0.30` | meta % corretiva |
| `vMetaMTTR` | `6` | meta MTTR (h) |
| `vCorAlerta` | `=If([% Corretiva]>vMetaCorretiva,'#be123c','#0f766e')` | cor condicional KPI |

## Medidas (Set Analysis)
| Medida | Expressão |
|---|---|
| Total de Ordens | `Count(ordem_id)` |
| Backlog | `Count({<status-={'Concluída'}>} ordem_id)` |
| Backlog Crítico | `Count({<status-={'Concluída'},prioridade={'Alta'}>} ordem_id)` |
| Custo Total | `Sum(custo_brl)` |
| Custo Corretiva | `Sum({<tipo_ordem={'Corretiva'}>} custo_brl)` |
| % Custo Corretiva | `Sum({<tipo_ordem={'Corretiva'}>} custo_brl)/Sum(custo_brl)` |
| Horas de Parada | `Sum(horas_parada)` |
| % Corretiva | `Count({<tipo_ordem={'Corretiva'}>} ordem_id)/Count(ordem_id)` |
| % Preventiva | `Count({<tipo_ordem={'Preventiva'}>} ordem_id)/Count(ordem_id)` |
| MTTR (h) | `Avg({<tipo_ordem={'Corretiva'},status={'Concluída'}>} horas_reparo)` |
| MTBF (dias) | `(Max(data_abertura)-Min(data_abertura))/Count({<tipo_ordem={'Corretiva'}>} ordem_id)` |
| Disponibilidade aprox. | `1-(Sum(horas_parada)/(24*(Max(data_abertura)-Min(data_abertura)+1)))` |
| Idade Média Backlog | `Avg({<status-={'Concluída'}>} vHoje-data_abertura)` |
| Backlog >30 dias | `Count({<status-={'Concluída'},data_abertura={"<$(=Date(vHoje-30))"}>} ordem_id)` |
| Custo/Hora Parada | `Sum(custo_brl)/Sum(horas_parada)` |
| Ordens Mês Atual | `Count({<ano_mes={'$(=Date(vHoje,'YYYY-MM'))'}>} ordem_id)` |
| Variação MoM | `(Count({<ano_mes={'$(=Date(vHoje,'YYYY-MM'))'}>} ordem_id)/Count({<ano_mes={'$(=Date(AddMonths(vHoje,-1),'YYYY-MM'))'}>} ordem_id))-1` |
| Pareto Acumulado | `Rangesum(Above(Sum(horas_parada),0,RowNo()))/Sum(TOTAL horas_parada)` |
| Top Equipamento Parada | `FirstSortedValue(equipamento,-Aggr(Sum(horas_parada),equipamento))` |

## Dimensões calculadas
- `Faixa Custo`: `=If(custo_brl<1000,'< R$ 1 mil',If(custo_brl<10000,'R$ 1–10 mil','> R$ 10 mil'))`
- `Trimestre`: `='Q'&Ceil(Month(data_abertura)/3)&'/'&Year(data_abertura)`
- Drill-down: Planta → Área → Equipamento; Ano → Trimestre → Ano-Mês.
