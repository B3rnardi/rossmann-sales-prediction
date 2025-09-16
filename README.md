# Projeto de Previsão de Vendas - Rossmann

Análise de dados e construção de um modelo de Machine Learning para prever as vendas diárias da rede de drogarias europeia Rossmann. O projeto vai desde a análise exploratória dos dados até o desenvolvimento e otimização de um modelo preditivo, resultando em insights acionáveis para o negócio.

---

## Objetivo de Negócio

O objetivo principal deste projeto é utilizar dados históricos para prever as vendas futuras com alta precisão. Uma previsão acurada permite à Rossmann otimizar áreas críticas como:
* **Gestão de Estoque:** Evitar excesso de produtos parados e, principalmente, a falta de produtos em dias de alta demanda.
* **Alocação de Pessoal:** Dimensionar as equipes de cada loja de acordo com a previsão de movimento.
* **Planejamento de Marketing:** Entender o impacto real das promoções e direcionar os investimentos de forma mais eficaz.

---

## Análise Exploratória de Dados (EDA) - Principais Descobertas

A análise inicial dos dados revelou padrões de consumo e performance cruciais:

1.  **Forte Sazonalidade Anual:** As vendas seguem um ritmo anual previsível, com um pico massivo em Dezembro devido às festas de fim de ano, e um pico secundário em Julho, correspondente às férias de verão na Europa.
2.  **Promoções como Amplificadores:** As promoções não criam novos picos de venda, mas **amplificam drasticamente** a sazonalidade já existente. O impacto de uma promoção em Dezembro é exponencialmente maior do que em um mês de baixa temporada.
3.  **O Perfil da Loja Campeã:** As lojas do **Tipo 'b'** se destacam com vendas significativamente superiores. A análise mostrou que elas possuem um perfil único: estão localizadas em áreas de altíssima competição (centros urbanos) e são as únicas a oferecer um sortimento de produtos "extra".

---

## Modelagem Preditiva e Performance

Para a previsão, foi utilizado um modelo **LightGBM Regressor**. O desenvolvimento foi feito de forma iterativa:

* **Modelo V1.0:** Uma primeira versão foi criada com features básicas, alcançando um RMSE (erro médio) de **€1730**. A análise deste modelo mostrou que ele era muito "conservador", subestimando os picos de venda.

* **Modelo V2.0:** A versão final incluiu **features avançadas** (como vendas da semana anterior e médias móveis) e uma **transformação logarítmica** da variável alvo para melhor capturar a volatilidade. O resultado foi um **RMSE final de €991.53**.

> **Isso representa uma melhoria de 42.71% na precisão do modelo**, transformando-o de um protótipo em uma ferramenta de negócio robusta.

---

## Conclusões e Recomendações para o Negócio

O modelo V2.0, com sua alta performance, permite as seguintes ações estratégicas:

1.  **Otimizar o Estoque e Pessoal:** Utilizar as previsões diárias do modelo para ajustar os níveis de inventário e a escala das equipes, reduzindo custos e evitando perdas de vendas.
2.  **Focar em Lojas de Alta Competição:** Priorizar a expansão e o investimento em locais com perfil semelhante ao das lojas Tipo 'b' (alta densidade comercial), garantindo que ofereçam um sortimento de produtos "extra" como diferencial.
3.  **Maximizar o Marketing de Fim de Ano:** Concentrar o orçamento e esforço de marketing em Novembro e Dezembro, utilizando promoções agressivas para amplificar o pico natural de vendas e maximizar a receita anual.

---

## 🛠️ Tecnologias Utilizadas
* Python
* Pandas & NumPy
* Matplotlib & Seaborn
* Scikit-learn
* LightGBM
* Git & GitHub
* VS Code / Jupyter Notebook