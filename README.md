# Previsão do preço do boi gordo: regressão, machine learning e LSTM

Trabalho da disciplina **Introdução à Modelagem Econômica e Ciência de Dados** (UFJF, 2026), Prof. Paulo C. Coimbra.
Autor: João Paulo B. Ribeiro.

O projeto compara modelos de previsão do preço médio mensal do **Indicador do Boi Gordo CEPEA/ESALQ** (R$/@), um mês à frente:
regra ingênua, regressão linear com defasagem (com e sem dummies mensais), floresta aleatória, XGBoost e LSTM, além de um GARCH(1,1)
para a volatilidade. Os últimos 36 meses da amostra (nov/2023 a out/2026) formam o período de teste fora da amostra.

## Principais resultados

No teste de 36 meses, a regressão com uma defasagem e dummies mensais teve o menor erro (RMSE 15,5% menor que o da regra ingênua), seguida pela LSTM (9,3% menor). Floresta aleatória e XGBoost ficaram próximos da regra ingênua. O teste de Diebold-Mariano não rejeita a igualdade de acurácia frente à regra ingênua (n = 36). Os resultados se mantêm nas verificações de robustez. Detalhes no artigo.

## Estrutura

| Pasta / arquivo | Conteúdo |
| --- | --- |
| `artigo/Artigo_Etapa3_boi_gordo.pdf` | Rascunho do artigo científico (IMRaD, ABNT) – versão em PDF |
| `artigo/Artigo_Etapa3_boi_gordo.docx` | Rascunho do artigo – versão editável (Word) |
| `notebooks/etapa2_eda_modelagem.ipynb` | Etapa 2: análise exploratória, teste ADF e regressões A e B |
| `notebooks/etapa3_resultados_robustez.ipynb` | Etapa 3: PACF, diagnósticos, GARCH, ML, LSTM, Diebold-Mariano e robustez |
| `dados/base_tratada_coimbra.xlsx` | Base de dados do projeto (aba `modelagem_mensal`) |
| `resultados/` | Figuras e tabelas geradas pelo notebook da Etapa 3 |
| `requirements.txt` | Bibliotecas Python necessárias |

## Como reproduzir

1. Abra o notebook desejado no Google Colab (ou Jupyter).
2. Coloque `base_tratada_coimbra.xlsx` na mesma pasta do notebook (no Colab: ícone de pasta → upload).
3. No Colab, rode antes `!pip install arch xgboost`.
4. Execute todas as células. As sementes aleatórias são fixas; o notebook da Etapa 3 leva cerca de 2 minutos.

## Dados e licença

Fonte: Centro de Estudos Avançados em Economia Aplicada (Cepea/Esalq-USP), Indicador do Boi Gordo CEPEA/ESALQ, à vista, São Paulo.
Os dados do Cepea são disponibilizados sob licença **CC BY-NC** (uso não comercial, com atribuição). A série mensal é a média das
cotações diárias publicadas desde 23/07/1997.

## Uso de IA generativa

O código foi gerado com apoio do Claude (Anthropic) e executado e conferido pelo autor. Os detalhes estão na declaração de uso de IA do artigo.
