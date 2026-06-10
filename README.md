# Segmentação de Campanhas de Marketing com K-Means

Este projeto tem como objetivo realizar a análise e segmentação de campanhas de marketing utilizando o algoritmo de aprendizado de máquina **K-Means Clustering**. O foco é identificar padrões de performance em termos de custo, cliques, impressões e valor de conversão.

---

## Sobre o Projeto
Através de dados que simulam campanhas reais (Google Ads/Marketing), o projeto explora o comportamento das campanhas para otimizar a tomada de decisão estratégica. Como físico, apliquei o conceito de "espaço de configuração" para entender como o algoritmo agrupa os dados em diferentes estados de performance.

### Etapas Realizadas:
1. **Geração de Dados:** Criação de um conjunto de dados simulado com consistência lógica entre campanhas e métricas financeiras.
2. **Limpeza e Tratamento:** Preparação e limpeza dos dados.
3. **Análise Exploratória:** Normalização dos dados via `StandardScaler` para garantir que todas as métricas contribuíssem de forma equilibrada.
4. **Modelagem (K-Means):**
   - Aplicação do **Método do Cotovelo** para definição do número ideal de clusters (*k*).
   - Treinamento do modelo com `n_init=10` para assegurar a busca pelo mínimo global da inércia.
5. **Interpretação:** Agrupamento dos resultados e visualização dos perfis de performance (Baixo investimento vs. Alta Performance).

---

## Tecnologias Utilizadas
- **Linguagem:** Python
- **Manipulação de Dados:** Pandas, NumPy
- **Machine Learning:** Scikit-learn (KMeans, StandardScaler)
- **Visualização:** Matplotlib

---

## Resultados Principais
A análise identificou três grupos distintos (Clusters):
- **Cluster 0:** Campanhas de baixo investimento/baixo retorno.
- **Cluster 1 & 2:** Campanhas de alta performance, onde observou-se uma relação linear entre investimento e receita.

---

## Como executar
1. Clone este repositório
2. Abra o arquivo KMeans_Marketing_Campanhas.ipynb no Google Colab ou Jupyter Notebook.
3. Execute as células sequencialmente para gerar os gráficos e a segmentação.

Projeto desenvolvido como parte do estudo de Ciência de Dados e Machine Learning.
