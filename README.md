# 🛍️ Análise de Vendas com Pandas

Este projeto apresenta uma análise de dados fictícios de vendas de uma loja online.  
O objetivo é praticar **manipulação e exploração de dados** utilizando **Python e Pandas**, sem uso de bibliotecas externas de visualização.

---

## 🧭 Objetivo

Simular uma rotina real de análise de dados, aplicando as etapas:
- Leitura e exploração de um arquivo CSV;
- Criação de novas colunas (ex: `valor_total`);
- Agrupamentos e cálculos com `groupby`;
- Manipulação de datas e extração de informações mensais;
- Exportação de dados processados para um novo arquivo CSV.

---

## 🧰 Tecnologias utilizadas

- **Python 3**
- **Pandas**

---

## 📂 Estrutura do projeto

analise-vendas-pandas/

├── vendas_loja.csv # dataset original (fictício)

├── analise_vendas.ipynb # notebook com o código e explicações

├── vendas_processadas.csv # arquivo final exportado

└── README.md # documentação do projeto


---

## 🧩 Etapas da análise

1. Importação e leitura do dataset  
2. Exploração inicial (info, describe, valores nulos)  
3. Criação da coluna `valor_total`  
4. Filtragem de dados (ex: apenas Eletrônicos)  
5. Agrupamentos com `groupby`  
   - Total de vendas por cidade  
   - Média por método de pagamento  
   - Produto mais vendido  
   - Mês de maior faturamento  
6. Conversão de datas e criação da coluna `mes`  
7. Exportação do DataFrame processado

---

## 🧠 Resultados e aprendizados

Durante o projeto, pratiquei:
- Limpeza e transformação de dados com Pandas  
- Uso de métodos como `.groupby()`, `.sum()`, `.mean()` e `.sort_values()`  
- Extração de partes de datas com `.dt.month`  
- Criação de colunas derivadas e exportação com `.to_csv()`  

O exercício reforçou a importância de um fluxo de análise estruturado — entender os dados, tratá-los, e só depois extrair insights.

---
