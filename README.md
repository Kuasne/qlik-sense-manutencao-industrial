# Dashboard de Manutenção Industrial — Qlik Sense

Projeto prático de portfólio em **Qlik Sense**, simulando a análise de ordens de manutenção de uma planta industrial — o mesmo tipo de dado que nasce no módulo **SAP PM** (Plant Maintenance).

> ⚠️ **Dados 100% fictícios**, gerados para estudo. Nenhum dado real de empresa foi usado.

## Autor
**Lorenzo Gabriel Almeida Silva** — profissional de TI com atuação em sustentação SAP (PM, QM e PP), SQL, Excel avançado e Qlik Sense. Graduado em Administração (UBM) e cursando Engenharia de Software (UNIFAA).

## O problema
Gestores de manutenção precisam responder rápido:
- Quais equipamentos mais param a planta? (Pareto de downtime)
- Qual o tempo médio entre falhas (MTBF) e de reparo (MTTR)?
- Quanto custa manter cada equipamento/área?
- Como está o backlog de ordens abertas?

## O que o dashboard mostra
1. **Visão Executiva** — KPIs: ordens abertas/fechadas, custo total, horas de parada, MTBF, MTTR, % corretiva x preventiva.
2. **Confiabilidade** — MTBF/MTTR por equipamento e área, tendência mensal de falhas.
3. **Custos** — custo por equipamento, área, tipo de ordem e equipe; top 10 equipamentos mais caros.
4. **Backlog e Priorização** — ordens abertas por prioridade, idade do backlog, aguardando material/parada.
5. **Pareto de Paradas** — tipos de falha que concentram as horas de parada (regra 80/20).

## Estrutura do repositório
```
projeto-qlik-sense-manutencao/
├── README.md                  ← este arquivo
├── GUIA_DE_CONSTRUCAO.md      ← passo a passo no Qlik Sense Desktop/Cloud
├── MEDIDAS_E_DIMENSOES.md     ← medidas mestras e dimensões com expressões
├── PONTOS_DE_ENTREVISTA.md    ← como apresentar o projeto em entrevista
├── dados/
│   └── ordens_manutencao.csv  ← 650 ordens fictícias (2025)
└── script/
    └── load_script.qvs        ← script de carga comentado
```

## Modelo de dados
Tabela fato `Ordens` (650 linhas) + calendário derivado da data de abertura.
Campos: ordem, equipamento, área, planta, tipo de ordem, tipo de falha, prioridade, status, datas de abertura/fechamento, horas de parada, horas de reparo, custo (R$) e equipe responsável.

## Como rodar
1. Abra o Qlik Sense Desktop ou o Qlik Cloud e crie um app novo.
2. No Editor de Carga de Dados, cole o conteúdo de `script/load_script.qvs` ajustando o caminho do CSV.
3. Carregue os dados e monte as pastas seguindo `GUIA_DE_CONSTRUCAO.md`.

## Conceitos demonstrados
- Script de carga com campos calculados e calendário mestre
- Medidas mestras com Set Analysis
- KPIs de manutenção: MTBF, MTTR, backlog, Pareto
- Filtros associativos e drill-down por área → equipamento
- Storytelling de dados para gestão industrial
