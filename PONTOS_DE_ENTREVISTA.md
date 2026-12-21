# Como Apresentar o Projeto em Entrevista

## Pitch de 30 segundos
"Eu trabalho com sustentação SAP PM, QM e PP e uso Qlik Sense no dia a dia. Para praticar e mostrar meu trabalho, criei um dashboard de manutenção industrial com dados fictícios no formato de ordens do SAP PM: ele mostra MTBF, MTTR, backlog, custo por equipamento e o Pareto das paradas. A ideia é o gestor enxergar em segundos onde a planta perde tempo e dinheiro."

## Perguntas prováveis e respostas honestas
- **"Os dados são reais?"** — Não, são fictícios gerados por script para portfólio. O formato imita uma extração de ordens do SAP PM.
- **"Como calculou o MTBF?"** — Período analisado dividido pelo número de falhas corretivas. Em produção eu usaria horas de operação do equipamento; sei a diferença e simplifiquei de propósito.
- **"O que é Pareto aqui?"** — Poucos tipos de falha concentram a maior parte das horas de parada; atacando esses poucos, ganha-se a maior parte do resultado.
- **"Por que Qlik e não Power BI?"** — Qlik Sense é minha ferramenta forte de visualização hoje; o raciocínio de modelagem e KPI é o mesmo em qualquer BI.
- **"Como ligaria isso ao SAP de verdade?"** — Extração das tabelas de ordem (ex.: AUFK/AFRU no PM) via SQL ou conector, carga incremental no Qlik e as mesmas medidas mestras.

## O que destacar do seu perfil
- Vivência real com SAP PM/QM/PP — você conhece a origem do dado, não só o gráfico.
- SQL + Excel avançado + Qlik: ponta a ponta, da extração à apresentação.
- Engenharia de Software em curso: base para evoluir para front-end e automação.
- Honestidade: projeto de estudo declarado como estudo. Isso passa confiança.

## Não inventar
- Não diga que o dashboard roda em produção nem que usa dados da CSN.
- Não afirme Power BI, APIs ou módulos SAP que você não usa (MM/SD, FI etc.).
