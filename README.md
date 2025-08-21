# Previs-o-F1
Este projeto de ciência de dados desenvolve um sistema para simular o grid de largada de corridas de Fórmula 1 usando machine learning. O sistema utiliza dados históricos de qualificação para treinar e comparar dois modelos preditivos: uma Regressão Linear como base e um Random Forest como modelo avançado.

A principal característica do sistema é a engenharia de features para criar "Fatores de Desempenho" para equipes e pilotos, calculados a partir da performance na temporada anterior. O modelo também implementa uma lógica híbrida para tratar pilotos novatos, utilizando dados de sua temporada de estreia para garantir previsões mais relevantes. O resultado final é a geração de um grid de largada simulado, permitindo a análise e comparação da eficácia de diferentes abordagens de modelagem.

As tecnologias centrais utilizadas incluem Python e o ambiente Google Colab, com as bibliotecas fastf1 para coleta de dados, pandas para manipulação, scikit-learn para a modelagem e avaliação, e matplotlib/seaborn para visualização.
