# 💊 pharma-retail-ds

> **Data Science aplicada ao varejo farmacêutico** — projetos, análises e modelos focados nos problemas reais de redes de farmácias, distribuidoras e plataformas do setor.

[![Python](https://img.shields.io/badge/Python-3.10%2B-blue?logo=python)](https://www.python.org/)
[![Jupyter](https://img.shields.io/badge/Jupyter-Notebooks-orange?logo=jupyter)](https://jupyter.org/)
[![Status](https://img.shields.io/badge/Status-Em%20construção-yellow)]()
[![Setor](https://img.shields.io/badge/Setor-Varejo%20Farmacêutico-green)]()

---

## Por que esse repositório existe

O varejo farmacêutico movimenta mais de **R$ 200 bilhões por ano no Brasil** e ainda opera com decisões de estoque, precificação e mix baseadas em intuição ou planilhas estáticas.

Problemas como **ruptura de estoque**, **sazonalidade ignorada** (dengue, gripe, inverno), **mix ineficiente** e **fuga de clientes** têm solução com dados — mas faltam profissionais que entendam tanto a ciência de dados quanto o contexto do setor.

Este repositório reúne meus projetos práticos nessa interseção: modelos reais, dados do setor (públicos ou sintéticos com padrões reais), e sempre com foco no **impacto de negócio**, não só na métrica do modelo.

---

## 📁 Estrutura do Repositório

```
pharma-retail-ds/
│
├── 📂 forecasting/          # Previsão de demanda e ruptura de estoque
├── 📂 churn/                # Retenção de clientes e análise de fidelidade
├── 📂 pricing/              # Elasticidade e estratégias de precificação (OTC e dermocosméticos)
├── 📂 nlp-regulatorio/      # NLP aplicado a bulas, alertas ANVISA e texto não estruturado
├── 📂 mix-portfolio/        # Análise de mix, curva ABC e otimização de portfólio
├── 📂 datasets/             # Datasets públicos e sintéticos utilizados nos projetos
└── 📂 utils/                # Funções auxiliares reutilizáveis entre os projetos
```

> Cada pasta contém um `README.md` próprio com contexto do problema, metodologia e resultados.

---

## 🔬 Projetos

### Em desenvolvimento

| Projeto | Problema de Negócio | Técnicas | Status |
|---|---|---|---|
| [Forecasting de Demanda →](./forecasting/) | Reduzir ruptura de estoque em farmácias com previsão por SKU | Prophet, LightGBM, features sazonais (epidemiológicas + calendário) | 🔄 Em andamento |
| [Análise de Mix e Curva ABC →](./mix-portfolio/) | Identificar produtos que devem ser mantidos, descontinuados ou promovidos | Clustering, market basket analysis, RFM | 🔄 Em andamento |

### Planejados

| Projeto | Problema de Negócio | Técnicas |
|---|---|---|
| [Churn de Clientes →](./churn/) | Prever quais clientes de programas de fidelidade estão prestes a abandonar | Survival analysis, XGBoost, SHAP |
| [NLP em Regulatório →](./nlp-regulatorio/) | Extrair informações estruturadas de bulas e alertas ANVISA | BERT, LLMs, RAG |
| [Elasticidade de Preço →](./pricing/) | Modelar sensibilidade a preço em OTC e dermocosméticos | Regressão, A/B testing, otimização |

---

## 🏥 Contexto do Setor

Se você não é do varejo farmacêutico, alguns contextos ajudam a entender as escolhas de modelagem:

- **CMED**: A Câmara de Regulação do Mercado de Medicamentos controla o preço máximo de medicamentos — modelos de precificação precisam respeitar esse limite. A liberdade fica nos OTCs, genéricos e dermocosméticos.
- **Sazonalidade epidemiológica**: Diferente do varejo geral, farmácias têm picos atrelados a surtos de dengue, gripe e COVID — que não aparecem em features de calendário padrão.
- **Ruptura x Margem**: O maior dilema operacional. Estoque alto protege de ruptura mas corrói a margem. Modelos precisam balancear custo de oportunidade dos dois lados.
- **Programas de fidelidade**: Redes como Droga Raia e Ultrafarma têm bases de dezenas de milhões de clientes — churn e personalização são problemas de alto impacto.

---

## 🛠️ Stack

```python
# Manipulação e análise
pandas, numpy, polars

# Visualização
matplotlib, seaborn, plotly

# Machine Learning
scikit-learn, lightgbm, xgboost

# Séries temporais
prophet, statsmodels

# NLP
transformers, spacy, langchain

# Deploy
fastapi, docker

# Ambiente
jupyter, anaconda, python 3.10+
```

---

## 📊 Datasets Utilizados

| Dataset | Fonte | Uso |
|---|---|---|
| Store Item Demand Forecasting | Kaggle | Base para modelos de forecasting |
| DATASUS — SCTIE | Ministério da Saúde (público) | Contexto epidemiológico e sazonalidade |
| Dados sintéticos de farmácia | Gerados neste repo | Simulações com padrões reais do setor |

> **Nota sobre dados reais:** projetos baseados em dados de trabalho sempre utilizam versões anonimizadas ou substituídas por dados sintéticos com as mesmas distribuições estatísticas.

---

## 🚀 Como usar

```bash
# Clone o repositório
git clone https://github.com/LucasMnez/pharma-retail-ds.git
cd pharma-retail-ds

# Crie e ative o ambiente virtual
python -m venv venv
source venv/bin/activate  # Linux/Mac
# venv\Scripts\activate   # Windows

# Instale as dependências
pip install -r requirements.txt

# Abra o Jupyter
jupyter notebook
```

Cada projeto tem seu próprio `requirements.txt` caso queira rodar de forma isolada.

---

## 📝 Artigos Relacionados

Os notebooks deste repositório acompanham artigos técnicos publicados no Medium. Cada projeto tem o link para o artigo correspondente no seu `README.md`.

> 🔗 Acompanhe as publicações: [medium.com/@lucas.mnez](#) *(em breve)*

---

## 👤 Sobre o Autor

**Lucas Menezes da Silva**
Tech Lead & Especialista em Data Science — Varejo Farmacêutico

Atuo na **Promofarma**, maior marketplace de produtos farmacêuticos do Brasil, onde combino engenharia de dados com ciência de dados para resolver problemas reais do setor.

Graduado pela **FIAP**, cursando **MBA em Data Science & AI (FIAP)**.

Meu objetivo é me tornar a referência em aplicação de Data Science no varejo farmacêutico brasileiro.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Lucas%20Menezes-blue?logo=linkedin)](https://www.linkedin.com/in/lucas-menezes-da-silva-ksui/)
[![GitHub](https://img.shields.io/badge/GitHub-LucasMnez-black?logo=github)](https://github.com/LucasMnez)
[![Portfólio](https://img.shields.io/badge/Portfólio-Notion-white?logo=notion)](https://lucasmnez.notion.site/Meu-Portf-lio-1a3154424fde8077b04fd51d5b789677)

---

## 🤝 Contribuições e Contato

Este é um repositório pessoal focado em aprendizado e construção de autoridade no setor.

Se você trabalha no varejo farmacêutico e quer trocar ideias sobre aplicação de dados, ou se encontrou algum erro/melhoria nos notebooks — **fique à vontade para abrir uma issue ou me chamar no LinkedIn**.

---

<div align="center">

*"O varejo farmacêutico tem todos os dados. Falta transformá-los em decisões."*

⭐ Se este repositório foi útil, deixe uma estrela!

</div>
