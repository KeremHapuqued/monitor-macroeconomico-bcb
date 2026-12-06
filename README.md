# 📊 Monitor Macroeconômico — API Banco Central (SGS)

Aplicação em **Python** desenvolvida para automatizar a coleta, o tratamento e a visualização de indicadores macroeconômicos brasileiros diretamente da API de Dados Abertos do Banco Central do Brasil (BCB), com foco em análise de **juros reais** e apoio à alocação de carteiras.

---

## 🎯 Objetivo Econômico
Acompanhar a dinâmica entre a taxa básica de juros (**Selic**) e a inflação oficial (**IPCA**) é o ponto de partida para decisões de alocação entre renda fixa pós-fixada, prefixada e indexada à inflação. Este projeto elimina a coleta manual em planilhas e calcula automaticamente o **juro real ex-post**.

## 🛠️ Tecnologias Utilizadas
* **Linguagem:** Python 3.x
* **Coleta de Dados:** `requests` (API SGS - Banco Central do Brasil)
* **Análise e Tratamento:** `pandas` e `numpy`
* **Visualização Interativa:** `plotly` e `streamlit`

## 📂 Estrutura do Projeto
```text
monitor-macroeconomico-bcb/
├── data/               # Séries históricas tratadas (.csv)
├── src/
│   ├── extracao.py     # Requisições à API do Banco Central
│   └── analise.py      # Cálculo de inflação acumulada e juro real
├── app.py              # Dashboard interativo (Streamlit)
├── requirements.txt    # Dependências do projeto
└── README.md           # Documentação do repositório   