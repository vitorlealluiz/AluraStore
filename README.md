# 🏬 Alura Store Brasil — Data Analysis Project

> **Análise de desempenho comercial e operacional de uma rede de lojas de materiais diversos, utilizando Python e bibliotecas de Data Science.**

---

## 📘 Contexto do Projeto

A **Alura Store Brasil** é uma rede de lojas fictícia que comercializa diferentes tipos de produtos em múltiplas filiais.  
O objetivo deste projeto é **analisar o desempenho de vendas, satisfação do cliente e eficiência logística**, consolidando dados de várias lojas em um único ambiente analítico.

A partir dos dados coletados de cada unidade, foram realizadas **etapas de limpeza, integração, análise exploratória e visualização** para gerar insights estratégicos.

---

## 🎯 Objetivos da Análise

1. Consolidar e tratar os dados de quatro lojas diferentes em um único DataFrame.  
2. Calcular o **faturamento total e por loja**, identificando as mais rentáveis.  
3. Verificar as **categorias de produtos com maior volume de vendas**.  
4. Analisar a **avaliação média das lojas e produtos** para medir satisfação do cliente.  
5. Identificar os **produtos mais e menos vendidos**.  
6. Calcular o **frete médio por loja** e avaliar possíveis correlações com as vendas.  
7. Gerar **gráficos e insights visuais** para apoiar decisões de negócio.

---

## 🧠 Principais Insights

- As lojas apresentam **diferenças expressivas no faturamento**, indicando potencial de melhoria em algumas unidades.  
- Certas **categorias concentram a maior parte das receitas**, sugerindo foco estratégico nelas.  
- Produtos com **baixa avaliação média** tendem a apresentar também **menor volume de vendas**.  
- O **frete médio** varia significativamente entre as lojas, influenciando a percepção do cliente.  
- A integração dos dados permitiu **uma visão consolidada do desempenho geral da rede**.

---

## ⚙️ Metodologia

A análise foi desenvolvida seguindo o fluxo clássico de **Data Analysis / EDA (Exploratory Data Analysis)**:

1. **Importação dos Dados:**  
   Leitura dos arquivos CSV de cada loja a partir de URLs públicas hospedadas no GitHub da Alura.

2. **Preparação dos Dados:**  
   - Padronização de colunas e tipos de dados  
   - União das bases com `pd.concat()`  
   - Criação de colunas auxiliares (como `ID_Loja`)

3. **Análise Exploratória (EDA):**  
   - Agrupamentos com `groupby()`  
   - Estatísticas descritivas (`mean()`, `sum()`, `count()`)  
   - Comparações entre lojas e categorias

4. **Visualização:**  
   Criação de gráficos com `Matplotlib` e `Seaborn` para ilustrar:
   - Faturamento por loja  
   - Distribuição de vendas por categoria  
   - Avaliação média dos produtos  
   - Frete médio comparativo  

5. **Interpretação e Insights:**  
   Identificação de padrões, anomalias e oportunidades.

---

## 🧰 Tecnologias e Ferramentas Utilizadas

| Tecnologia | Descrição |
|-------------|------------|
| **Python 3.10+** | Linguagem de programação principal |
| **Pandas** | Manipulação e análise de dados tabulares |
| **Matplotlib / Seaborn** | Criação de visualizações e gráficos |
| **NumPy** | Operações matemáticas e estatísticas |
| **Google Colab** | Ambiente de desenvolvimento |
| **GitHub (Alura)** | Fonte dos datasets utilizados |

---

## 📂 Estrutura do Projeto

