# Dashboard de Manutenção Industrial — Qlik Sense

![Qlik Sense](https://img.shields.io/badge/Qlik%20Sense-Dashboard-0e7490)
![SAP PM](https://img.shields.io/badge/SAP-PM%20%7C%20QM%20%7C%20PP-12363e)
![SQL](https://img.shields.io/badge/SQL-Set%20Analysis-2dd4bf)
![Status](https://img.shields.io/badge/Portf%C3%B3lio-Lorenzo%20Almeida-f97316)

Projeto profissional de portfólio em **Qlik Sense**, simulando ordens de manutenção industrial no padrão de dados do **SAP PM**. Tema customizado, master items com Set Analysis, 5 abas executivas e modelo associativo completo.

> Dados 100% fictícios (650 ordens, 2025), gerados para estudo. Nenhum dado real de empresa.

## Dashboard
![Tela atual do dashboard Qlik Sense de Manutenção Industrial](docs/dashboard.png)

## Autor
**Lorenzo Gabriel Almeida Silva** — TI / sustentação SAP (PM, QM e PP), SQL, Excel avançado e Qlik Sense. Administração (UBM, 2019–2022), Engenharia de Software em curso (UNIFAA, 2024–2027). Barra Mansa/RJ, disponibilidade para mudança.

## Insights (dados do projeto)
- **R$ 7,54 milhões** de custo total e **2.223 horas** de parada em 650 ordens.
- **43% corretiva × 38% preventiva** — acima da meta de 30% corretiva: oportunidade de migrar para preventiva/preditiva.
- **MTTR de 7,7 h** e **backlog de 56 ordens** abertas.
- Pareto de equipamentos: **Moinho de Bolas MB-02 (230 h)**, Forno Rotativo FR-01 (185 h) e Britador Primário BP-01 (184 h) lideram o downtime.
- Falhas mais frequentes: elétrica, sensor e lubrificação — foco do plano preventivo.

## As 5 abas
1. **Visão Executiva** — KPIs, custo por área, tendência mensal
2. **Confiabilidade** — MTBF/MTTR por equipamento, dispersão
3. **Custos** — top equipamentos, custo por equipe/área, treemap
4. **Backlog e Priorização** — idade, criticidade, tabela acionável
5. **Pareto de Paradas** — 80/20 por tipo de falha

Especificação completa de layout, filtros e drill-down: [`docs/LAYOUT_ABAS.md`](docs/LAYOUT_ABAS.md)

## Modelo de dados
```mermaid
erDiagram
    ORDENS ||--o{ CALENDARIO : "data_abertura"
    ORDENS {
        string ordem_id PK
        string equipamento
        string area
        string planta
        string tipo_ordem
        string tipo_falha
        string prioridade
        string status
        date data_abertura
        date data_fechamento
        float horas_parada
        float horas_reparo
        float custo_brl
        string equipe
    }
    CALENDARIO {
        date data_abertura PK
        int ano
        int mes
        string ano_mes
        string trimestre
    }
```

## Estrutura
```
├── README.md
├── IMPORTAR_NO_QLIK_CLOUD.md   importar no Qlik Cloud (checklist completo)
├── GUIA_DE_CONSTRUCAO.md       passo a passo no Qlik Sense
├── MEDIDAS_E_DIMENSOES.md      medidas base
├── PONTOS_DE_ENTREVISTA.md     apresentação do projeto
├── tema/tema_lorenzo_qlik.json tema customizado Qlik Sense
├── expressoes/MASTER_ITEMS.md  variáveis + Set Analysis avançado
├── docs/dashboard.png          foto atual da tela do dashboard
├── docs/dashboard.svg          versão vetorial do dashboard
├── docs/LAYOUT_ABAS.md         layout detalhado das 5 abas
├── dados/ordens_manutencao.csv 650 ordens fictícias
└── script/load_script.qvs      script de carga comentado
```

## Como rodar
**Qlik Cloud:** siga [`IMPORTAR_NO_QLIK_CLOUD.md`](IMPORTAR_NO_QLIK_CLOUD.md) —
criar o app, enviar `dados/ordens_manutencao.csv` como arquivo de dados,
colar `script/load_script.qvs` (caminho já validado:
`lib://:DataFiles/ordens_manutencao.csv`), recarregar, criar variáveis e
master items de `expressoes/MASTER_ITEMS.md` e montar as 5 abas pelo
checklist do guia.

**Qlik Sense Desktop:** mesmo roteiro, trocando apenas o `FROM` do script
pela conexão de pasta local onde estiver o CSV.

## Conceitos demonstrados
Script de carga e calendário mestre · Set Analysis e variáveis · MTBF/MTTR/backlog/Pareto · tema customizado · drill-down associativo · storytelling executivo para gestão industrial.
