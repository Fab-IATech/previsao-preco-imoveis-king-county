# Previsão de Preço de Imóveis — King County (EUA)

Pipeline de ciência de dados ponta a ponta para prever o valor de venda (`price`) de imóveis do condado de King County (EUA), a partir de características físicas e de localização.

## Problema e dataset

- **Variável-alvo:** `price` (valor numérico contínuo, em dólares).
- **Por que importa:** estimativas de preço confiáveis ajudam imobiliárias e compradores/vendedores a negociar e tomar decisões de financiamento com mais segurança.
- **Dataset:** `kc_house_data.csv` — Opção A do desafio, ~21 mil registros de vendas de imóveis, com colunas como quartos, banheiros, área construída, área do terreno, andares, estado de conservação, zipcode, latitude e longitude.

## Técnicas e tecnologias utilizadas

- **Linguagem/ambiente:** Python 3, Jupyter Notebook.
- **Bibliotecas:** pandas, numpy, matplotlib, seaborn, scikit-learn, statsmodels, joblib.
- **EDA:** estatística descritiva, histogramas, dispersão, mapa de calor de correlação (Pearson).
- **Data Prep:** remoção de duplicatas, imputação por mediana (quando aplicável), tratamento de outliers via regra IQR e remoção de erro pontual conhecido (bedrooms=33).
- **Feature Engineering:** `idade_imovel`, `foi_reformado`, `preco_por_m2` (apenas para leitura/EDA).
- **Preparação para modelagem:** one-hot encoding de faixas de `zipcode`, análise de multicolinearidade via VIF, split 80/20, `StandardScaler`.
- **Modelagem:** Regressão Linear (modelo base) com diagnóstico de overfitting (treino vs. teste); comparação opcional com KNN Regressor.
- **Avaliação:** MAE, MSE, RMSE, R², gráfico real vs. previsto e distribuição de resíduos.

## Estrutura do repositório

```
projeto/
├── data/
│   ├── raw/              # dataset original (kc_house_data.csv)
│   ├── processed/        # dataset limpo/tratado
│   └── final/             # recorte usado na modelagem
├── models/
│   └── v1/
│       ├── modelo_regressao_v1.pkl
│       └── metricas_v1.json
├── notebooks/
│   └── analise_preditiva_imoveis.ipynb
├── outputs/
│   └── figures/
├── src/                    # (opcional) módulos .py
├── requirements.txt
├── .gitignore
└── README.md
```

## Como executar

1. Clone o repositório e crie um ambiente virtual:
   ```bash
   python -m venv .venv
   source .venv/bin/activate   # Windows: .venv\Scripts\activate
   pip install -r requirements.txt
   ```
2. Baixe/coloque o arquivo `kc_house_data.csv` em `data/raw/`.
3. Abra `notebooks/analise_preditiva_imoveis.ipynb` no Jupyter e execute as células em ordem.
4. O modelo treinado e as métricas serão salvos automaticamente em `models/v1/`.

## Versão do modelo

- **Versão atual:** `v1`
- **Métricas de desempenho:** ver `models/v1/metricas_v1.json` (MAE, MSE, RMSE, R², data de treinamento e variáveis utilizadas).

## Melhorias futuras (v2, v3...)

- Testar modelos com regularização (Ridge/Lasso) para lidar melhor com colinearidade residual.
- Testar modelos não lineares (Random Forest, Gradient Boosting) para capturar relações mais complexas.
- Aplicar validação cruzada k-fold para estimativas de erro mais robustas.
- Enriquecer o dataset com variáveis externas (proximidade de escolas, transporte público, etc.).

## Vídeo de apresentação

[Inserir aqui o link do vídeo no Google Drive]
