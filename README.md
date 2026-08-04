# Dashboard de Manutenção Preditiva & Engenharia de Dados Siderúrgicos

Este projeto apresenta uma solução ponta a ponta de Engenharia de Dados e Business Intelligence aplicada ao monitoramento de ativos críticos em uma planta siderúrgica. O objetivo é transformar leituras brutas de sensores em uma central de diagnóstico para equipes de confiabilidade mecânica e tomada de decisão.

![prints](print_dashboard3.png)
---

## 🛠️ Estrutura do Repositório

O projeto foi desenvolvido utilizando **Python (Pandas/NumPy)** para ETL, **SQLite** para análises ad-hoc via queries avançadas e **Power BI** para visualização de dados.

*   `MiniProjeto_Dados_Siderurgia.ipynb`: Notebook com o script gerador de dados, pipeline de limpeza de outliers/nulos e as queries SQL de auditoria.
*   `dashboard_dados_siderurgia.pbix`: Arquivo do Power BI com o painel dinâmico e modelagem Star Schema.
*   `cadastro_maquinas.csv`: Tabela Dimensão com o cadastro e características das máquinas.
*   `dados_sensores.csv`: Tabela Fato bruta contendo as leituras temporais de temperatura e vibração.
*   `sensores_limpos.csv`: Dados tratados e agregados pelo pipeline de dados prontos para consumo.

---

## ⚙️ Arquitetura e Engenharia de Dados

### 1. Modelagem Estrela (Star Schema)
Os dados foram estruturados seguindo boas práticas de modelagem dimensional:
*   **Tabela Fato (`dados_sensores`)**: Armazena o histórico contínuo de métricas numéricas mutáveis (temperatura e vibração).
*   **Tabela Dimensão (`cadastro_maquinas`)**: Armazena as características fixas e metadados dos ativos (Máquinas).

### 2. Pipeline de ETL (Python & Pandas)
*   **Tratamento de Ruídos e nulos:** Identificação e tratamento de códigos de erro industriais (ex: `-999`).
*   **Engenharia de Atributos:** Criação de regras de alarmes personalizadas por equipamento via lógica vetorizada (`np.select`), respeitando as tolerâncias de engenharia de cada ativo (ex: dados da Carcaça do Alto-Forno são analisados de forma diferente da dos dados da Empilhadeira Recuperadora de Minério).

---

## 🔍 Análises Avançadas em SQL

O repositório inclui queries em SQLite simulando investigações de falhas:
*   **Análise de Choque Térmico (Window Functions):** Uso de `LAG` e `PARTITION BY` para calcular variações bruscas de temperatura hora a hora, isoladas por equipamento.
*   **Desvio de Comportamento (CTEs):** Identificação de anomalias mecânicas caracterizadas por vibração maiores que 1.5x a própria média histórica de operação do ativo.
*   **Matriz de Severidade (`CASE WHEN`):** Classificação volumétrica de horas de operação em níveis Normal, Alerta e Crítico com base em margens percentuais de segurança.

---

## 📊 Dashboard (Power BI)

O relatório foi projetado com foco na experiência do usuário (UX) e em regras reais de manutenção preventiva:

*   **Identidade Visual Consistente:** Paletas de cores exclusivas para separar análises térmicas de mecânicas.
*   **Métricas de Engenharia:** Destaque para picos de estresse operacional em prol da uma visualização mais intuitiva por parte dos gestores.
*   **Linhas de Alerta Dinâmicas:** Uso de expressões em **DAX** (`SWITCH` e `SELECTEDVALUE`) para projetar linhas de referência móveis no eixo Y que mudam automaticamente de altura conforme o equipamento selecionado.
*   **Central de Diagnóstico:** Painel macro de volumetria de alertas integrado com análises temporais e em barras agrupadas para identificar se a causa raiz da falha é de origem térmica ou mecânica.

---

## 🚀 Como Executar
1. Instale as dependências com `pip install pandas numpy`
2. Execute o arquivo `.ipynb` para processar e gerar os dados limpos.
3. Abra o arquivo `.pbix` no Power BI Desktop para interagir com o dashboard.
  Ao abrir o arquivo `.pbix`, o Power BI exibirá um banner amarelo de alerta no topo da tela. 
  3.1. Clique no botão **Editar Parâmetros** direto no banner (ou vá em *Página Inicial > Transformar Dados > Editar Parâmetros*).
  3.2. Cole o caminho completo da pasta do seu computador onde você salvou os arquivos CSV (ex: `C:\Projetos\pandas_sql_power-bi`).
  3.3. Clique em **OK** e depois em **Aplicar Alterações**.
