# Previs-o-F1
# Simulador Preditivo de corrida Fórmula 1

##  Objetivo do Projeto

Este projeto de ciência de dados visa desenvolver e avaliar modelos de machine learning para simular o grid de largada de futuras corridas de Fórmula 1. O objetivo é criar uma previsão realista da qualificação, comparando a performance de um modelo de base (Regressão Linear) com um modelo mais avançado (Random Forest).
O sistema utiliza dados históricos oficiais para treinar os modelos e, em seguida, aplica "Fatores de Desempenho" calculados estatisticamente para refinar os resultados. A simulação final gera uma classificação completa, levando em conta a performance histórica de equipes e pilotos

## Lógica e Algoritmos

Modelo Preditivo Base: Um modelo de Machine Learning (Regressão Linear ou Random Forest) é treinado para aprender a relação fundamental entre os tempos das fases da qualificação (Q3_predito = f(Q1, Q2)).
  - Fatores de Desempenho: Para ajustar a previsão base, são calculados ajustes de tempo com base em dados históricos (temporada de 2024):
Fator de Equipe: Calculado a partir da posição média de classificação de cada equipe. Equipes mais fortes recebem um bônus de tempo.

  - Fator de Piloto (Lógica Híbrida):

  - Veteranos: O fator é calculado com base na sua posição média de classificação na temporada anterior.

  - Novatos: O fator é calculado com base na sua posição média de classificação nas corridas já ocorridas na temporada atual (2025).

  Simulação Final: A previsão final para cada piloto é a soma de todos os componentes:
Tempo Final = Previsão Base + Fator de Equipe + Fator de Piloto + Variação Aleatória Mínima

## Como Executar

1.  Clique no botão "Open in Colab" no topo deste notebook.
2.  No ambiente do Colab, execute todas as células em ordem (`Ambiente de execução -> Executar tudo`).
3.  O resultado final, com a tabela de probabilidades e o gráfico, será exibido ao final da execução.
