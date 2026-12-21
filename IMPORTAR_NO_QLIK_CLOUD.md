# Importar no Qlik Cloud — passo a passo

Autor: **Lorenzo Gabriel Almeida Silva**
App: **Manutenção Industrial — Lorenzo Almeida**
Tempo estimado: 60–90 minutos na primeira montagem.

> Pré-requisito: estar logado no tenant do Qlik Cloud (trial ou programa
> acadêmico) e ter baixado deste repositório `dados/ordens_manutencao.csv`,
> `script/load_script.qvs`, `expressoes/MASTER_ITEMS.md` e
> `tema/tema_lorenzo_qlik.json`.

## 1. Criar o app
- [ ] Na página inicial do Qlik Cloud, clique em **Adicionar novo → Novo app de análise**.
- [ ] Nome: `Manutenção Industrial — Lorenzo Almeida`.
- [ ] Descrição: `Dashboard de manutenção industrial (dados fictícios estilo SAP PM) — portfólio de Lorenzo Gabriel Almeida Silva.`
- [ ] Espaço: pessoal (ou o espaço do trial). Clique em **Criar** e abra o app.

## 2. Enviar o CSV (arquivo anexado)
- [ ] Dentro do app, abra **Editor de carga de dados**.
- [ ] Em **Fontes de dados** (painel direito), clique em **Adicionar** e envie
      `ordens_manutencao.csv` como **arquivo de dados** do espaço.
- [ ] Confirme que o arquivo aparece na lista de arquivos de dados com o nome
      exato `ordens_manutencao.csv` (sem `(1)`, sem espaços).

### Caminho validado para arquivo anexado no Qlik Cloud
No Qlik Cloud, arquivo enviado para o espaço é referenciado assim:

```qlik
FROM [lib://:DataFiles/ordens_manutencao.csv]
(txt, utf8, embedded labels, delimiter is ',');
```

- `:DataFiles` = arquivos de dados do espaço atual do app. É esse o caminho
  já usado em `script/load_script.qvs`.
- Se o CSV for enviado para um **espaço compartilhado** diferente do app,
  o caminho vira `lib://<nome-do-espaço>:DataFiles/ordens_manutencao.csv`.
- **Não** use `lib://Dados/...`: isso é conexão de pasta do Qlik Sense
  Desktop/Enterprise e não existe no Qlik Cloud.
- Atalho seguro: no Editor de carga, use **Selecionar dados** sobre o arquivo
  enviado e deixe o Qlik gerar o `FROM` — depois confira se bate com o acima.

## 3. Colar o script de carga e recarregar
- [ ] No Editor de carga, apague o conteúdo da seção principal (mantenha a
      seção gerada de variáveis, se existir, ou substitua tudo pelo script).
- [ ] Cole todo o conteúdo de `script/load_script.qvs`.
- [ ] Clique em **Carregar dados** e aguarde sem erros.
- [ ] Abra o **Visualizador do modelo de dados** e confira 2 tabelas:
      `Ordens` e `Calendario`, ligadas por `data_abertura`, sem chaves sintéticas.

### Validação da carga (valores esperados)
- [ ] `Ordens`: **650 linhas**.
- [ ] Custo total: **R$ 7.541.978** (aprox. R$ 7,54 mi).
- [ ] Horas de parada: **2.223 h** (aprox.).
- [ ] Backlog (status ≠ Concluída): **56 ordens**.
- [ ] Corretivas: **281 (43%)** · Preventivas: **245 (38%)**.
- [ ] Se o custo vier 100× maior, o separador decimal foi lido errado:
      o CSV usa ponto decimal (`6967.58`) e o script já trata isso com
      `Num#(..., '#,##0.00', '.', ',')` — confira se colou o script atual.

## 4. Variáveis e master items
Fonte completa: [`expressoes/MASTER_ITEMS.md`](expressoes/MASTER_ITEMS.md).

- [ ] **Variáveis** (botão `fx` / Variáveis): crie `vHoje`, `vAnoAtual`,
      `vMetaCorretiva`, `vMetaMTTR` e `vCorAlerta` com as definições do arquivo.
- [ ] **Itens mestres → Medidas**: crie as 19 medidas (Total de Ordens,
      Backlog, Backlog Crítico, Custo Total, Custo Corretiva, % Custo
      Corretiva, Horas de Parada, % Corretiva, % Preventiva, MTTR (h),
      MTBF (dias), Disponibilidade aprox., Idade Média Backlog,
      Backlog >30 dias, Custo/Hora Parada, Ordens Mês Atual, Variação MoM,
      Pareto Acumulado, Top Equipamento Parada).
- [ ] Formatos: moeda `R$ #.##0` para custos, `0,0%` para percentuais,
      `#,##0` para contagens e horas.
- [ ] **Itens mestres → Dimensões**: crie `Faixa Custo`, `Trimestre` e os
      drill-downs Planta → Área → Equipamento e Ano → Trimestre → Ano-Mês.

## 5. Tema (opcional, recomendado)
- [ ] Em **Configurações do app → Aparência/Tema**, importe
      `tema/tema_lorenzo_qlik.json` (se o tenant permitir temas customizados;
      no trial pode ser necessário espaço gerenciado — se não permitir,
      use o tema padrão e as cores petróleo/turquesa/laranja manualmente).

## 6. Montar as 5 abas — checklist
Especificação visual completa: [`docs/LAYOUT_ABAS.md`](docs/LAYOUT_ABAS.md).
Em todas as abas: painéis de filtro no topo e seleção associativa ativa.

### Aba 1 — Visão Executiva
- [ ] Filtros: planta, area, ano, tipo_ordem.
- [ ] 6 KPIs: Total de Ordens, Backlog, Custo Total, Horas de Parada, MTTR (h), % Corretiva.
- [ ] Barras: custo por area · Linha: ordens por ano_mes · Rosca: tipo_ordem.
- [ ] Tabela: top 5 equipamento por Horas de Parada.

### Aba 2 — Confiabilidade
- [ ] Filtros: equipamento, area, tipo_falha.
- [ ] KPIs: MTBF (dias), MTTR (h), falhas (corretivas), Disponibilidade aprox.
- [ ] Barras top 10 parada por equipamento · Linha falhas por ano_mes ·
      Dispersão MTBF × MTTR por equipamento.
- [ ] Tabela equipamento × falhas × MTBF × MTTR × parada × custo,
      formatação condicional no MTTR acima da meta (`vMetaMTTR`).

### Aba 3 — Custos
- [ ] Filtros: planta, equipe, tipo_ordem.
- [ ] KPIs: Custo Total, custo médio/ordem, % Custo Corretiva, Custo/Hora Parada.
- [ ] Barras horizontais top 10 custo por equipamento · Colunas empilhadas
      custo por ano_mes × area · Treemap area → equipamento.
- [ ] Tabela custo por equipe × tipo_ordem.

### Aba 4 — Backlog e Priorização
- [ ] Filtros: status, prioridade, equipe.
- [ ] KPIs: Backlog, Backlog Crítico, Idade Média Backlog, Backlog >30 dias,
      aguardando material.
- [ ] Barras backlog por status e por prioridade · Histograma de idade.
- [ ] Tabela acionável (só abertas): ordem_id, equipamento, prioridade,
      data_abertura, idade, status — ordenada por idade decrescente.

### Aba 5 — Pareto de Paradas
- [ ] Filtros: tipo_falha, area (excluir tipo_falha `—` nas seleções/gráfico).
- [ ] KPI: % da parada dos 3 principais tipos de falha.
- [ ] Gráfico combinado: barras de horas por tipo_falha (ordenado desc.) +
      linha Pareto Acumulado com linha de referência em 80%.
- [ ] Tabela tipo_falha × ocorrências × horas × custo × % acumulado.

## 7. Conferência final e publicação
- [ ] Sem seleções, KPIs batem com a validação do passo 3.
- [ ] Clicar em uma planta filtra todas as abas (associativo funcionando).
- [ ] Limpar seleções, deixar a Aba 1 como folha inicial.
- [ ] (Opcional) Publicar em espaço compartilhado/gerenciado e copiar o link
      do app para o currículo e para este repositório.

## Problemas comuns
| Sintoma | Causa provável | Correção |
|---|---|---|
| Erro "arquivo não encontrado" na carga | CSV não enviado ou nome alterado | Reenviar como `ordens_manutencao.csv` e conferir `lib://:DataFiles/...` |
| Custo 100× maior | Separador decimal | Usar o script atual (tratamento `Num#` com ponto decimal) |
| Datas como texto | Formato diferente de `YYYY-MM-DD` | Script usa `Date#(data_abertura,'YYYY-MM-DD')`; não alterar o CSV |
| KPI vazio | Medida criada com nome de campo errado | Conferir nomes em `expressoes/MASTER_ITEMS.md` (minúsculas, com `_`) |
| Tema não importa | Trial sem permissão de tema customizado | Seguir com tema padrão + cores manuais |
