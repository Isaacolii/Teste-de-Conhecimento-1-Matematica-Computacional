# Previsão de Custos de Transporte com Mínimos Quadrados

Ajuste de uma função afim aos custos mensais de transporte de um e-commerce, calculada à mão pelo método dos mínimos quadrados, para prever os próximos três meses.

## Sobre

Uma empresa de comércio eletrônico registrou seus custos de transporte durante 12 meses. O notebook resolve o problema em etapas:

| Etapa | O que faz |
|---|---|
| 1–2. Dados | Carrega os 12 meses e identifica a variável independente (mês) e a dependente (custo) |
| 3. Gráfico | Mostra a dispersão dos custos e o aumento de um mês para o outro |
| 4. Função | Encontra f(x) = ax + b com somatórios, sem matrizes, e confere com `np.polyfit` |
| 5–6. Interpretação | Explica o significado de *a* e *b* e desenha a reta sobre os dados |
| 7. Previsão | Calcula os custos dos meses 13, 14 e 15 |
| 8–9. Análise | Compara a função com os últimos meses reais e conclui |

## Resultado

Função encontrada:

```
f(x) = 1.791,61x + 42.204,55
```

- **a = 1.791,61:** o custo sobe, em média, cerca de R$ 1.800 por mês.
- **b = 42.204,55:** valor da reta no mês 0, o ponto de partida da tendência.

| Mês | Custo previsto |
|---|---|
| 13 | R$ 65.495,48 |
| 14 | R$ 67.287,09 |
| 15 | R$ 69.078,70 |

Nos meses 10 a 12, a função errou no máximo 1,44% em relação ao custo real.

## Tecnologias

Python · pandas · NumPy · Matplotlib · Jupyter

## Como executar

1. Abra `Teste_de_Conhecimento_1.ipynb` no [Google Colab](https://colab.research.google.com/) ou no Jupyter.
2. Deixe `base_custos_transporte.csv` na mesma pasta. No Colab, envie o arquivo pela aba **Arquivos**.
3. Execute todas as células.

## Estrutura

```
Teste_de_Conhecimento_1.ipynb   código, gráficos, cálculos e respostas de cada etapa
base_custos_transporte.csv      custos de transporte dos 12 meses
```

## Contexto

Teste de Conhecimento 1 (Fundamentos Matemáticos) da disciplina **Matemática Aplicada à Computação** — Sistemas de Informação, Universidade Federal do Amapá (Unifap), 2026.2.
