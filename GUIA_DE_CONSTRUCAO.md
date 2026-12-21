# Guia de Construção — Passo a Passo

Tempo estimado: 1h30–2h na primeira vez.

## 1. Preparar o ambiente
- **Qlik Sense Desktop** (Windows, gratuito) ou **Qlik Cloud** (qlikcloud.com, plano gratuito).
- Guarde `dados/ordens_manutencao.csv` numa pasta fácil, ex.: `Documentos/projeto-qlik/dados`.

## 2. Criar o app e a conexão
1. Crie um app novo: **Manutenção Industrial**.
2. Abra o **Editor de Carga de Dados**.
3. Crie uma conexão de pasta chamada **Dados** apontando para a pasta do CSV.
   - No Cloud: faça upload do CSV em *Adicionar dados* e ajuste o caminho no script.

## 3. Carregar os dados
1. Apague o script padrão e cole o conteúdo de `script/load_script.qvs`.
2. Confira se o caminho `lib://Dados/ordens_manutecao.csv` bate com a sua conexão.
3. Clique em **Carregar dados**. Devem entrar 650 ordens + calendário.
4. Abra o **Visualizador do Modelo de Dados** e confira a ligação `Ordens` ↔ `Calendario` por `data_abertura`.

## 4. Criar itens mestres
- Siga `MEDIDAS_E_DIMENSOES.md`: primeiro as dimensões, depois as medidas.
- Dê nome e descrição a cada medida — isso é o que recrutador/gestor vê como organização.

## 5. Montar as pastas
Monte na ordem: Visão Executiva → Confiabilidade → Custos → Backlog → Pareto.
- Use os gráficos especificados em `MEDIDAS_E_DIMENSOES.md`.
- Painéis de filtro fixos no topo: planta, área, tipo de ordem, ano.
- Título de cada gráfico como pergunta de negócio ("Quais equipamentos mais param a planta?").

## 6. Polimento
- Tema escuro ou claro consistente; uma cor de destaque para corretiva (vermelho) e preventiva (verde).
- Formate moeda em R$ e percentuais com 1 casa.
- Adicione caixa de texto na Visão Executiva: "Dados fictícios para portfólio".

## 7. Publicar no portfólio
1. Tire prints de cada pasta (sem dados reais — são fictícios).
2. Suba a pasta do projeto no GitHub com o README.
3. No README do GitHub, adicione os prints.
4. Linke o repositório no currículo/LinkedIn como "Projeto Qlik Sense — Dashboard de Manutenção Industrial".

## Extras para evoluir depois
- Trocar o CSV por extração SQL (você já sabe SQL — mostre a query no repo).
- Adicionar meta de % preventiva (ex.: 60%) com gauge.
- Criar alerta de backlog de alta prioridade acima de X ordens.
