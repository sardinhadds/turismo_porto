# Análise do Turismo em Portugal 🇵🇹

Projeto de **Análise Exploratória de Dados (EDA)** sobre o turismo em Portugal, com especial atenção às cidades mais procuradas, à distribuição das dormidas e à origem dos hóspedes.

O objetivo é explorar dados públicos, identificar padrões de comportamento dos turistas e apresentar os resultados através de visualizações gráficas.

## 🎯 Objetivos do projeto

- Identificar as cidades portuguesas com maior número de dormidas.
- Comparar a atividade turística entre Porto e Vila Nova de Gaia, na região do Douro.
- Analisar a distribuição dos hóspedes nacionais e estrangeiros.
- Identificar os principais países de origem dos turistas estrangeiros.
- Comparar as preferências dos visitantes internacionais nas cidades portuguesas mais procuradas.

## 🛠️ Tecnologias utilizadas

- **Python** — linguagem de programação.
- **Pandas** — manipulação, tratamento e análise dos dados.
- **Matplotlib** — criação de gráficos.
- **Seaborn** — visualização de dados e heatmaps.
- **Plotly** — criação de gráficos interativos.
- **Jupyter Notebook** — desenvolvimento e documentação das análises.
- **JSON** — formato dos dados de origem.

## 📊 Fontes de dados

Foram utilizados dois conjuntos de dados públicos disponibilizados no portal de dados abertos do Governo de Portugal:

| Dataset | Período analisado |
|---|---|
| Hóspedes nos estabelecimentos de alojamento turístico | 2025 |
| Dormidas nos estabelecimentos de alojamento turístico | Janeiro a agosto de 2026, com dados parciais de setembro |

Fontes:
- [Hóspedes nos estabelecimentos de alojamento turístico](https://dados.gov.pt/pt/datasets/hospedes-n-o-nos-estabelecimentos-de-alojamento-turistico-3)
- [Dormidas nos estabelecimentos de alojamento turístico](https://dados.gov.pt/pt/datasets/dormidas-n-o-nos-estabelecimentos-de-alojamento-turistico-4)

**Nota:** Os dois conjuntos de dados correspondem a períodos diferentes. Por isso, as análises de hóspedes e dormidas são apresentadas separadamente.

## 🔎 Etapas da análise

### 1. Importação e tratamento dos dados

- Leitura dos ficheiros JSON com Python.
- Conversão dos dados para DataFrames utilizando Pandas.
- Conversão da coluna de valores para formato numérico.
- Filtragem e organização dos registos para as análises.

### 2. Análise das dormidas

- Comparação entre Porto e Vila Nova de Gaia.
- Análise da distribuição das dormidas por tipo de alojamento.
- Identificação das 10 cidades com maior número de dormidas em Portugal.
- Comparação da participação das 10 cidades relativamente ao total nacional.

### 3. Análise dos hóspedes

- Comparação entre hóspedes nacionais e estrangeiros.
- Identificação das cidades mais procuradas por cada grupo.
- Comparação das três cidades mais visitadas.
- Identificação dos principais países de origem dos hóspedes estrangeiros.
- Análise da distribuição dos países de origem nas 10 cidades preferidas pelos visitantes internacionais.

## 📈 Principais resultados

### Dormidas

- O Porto representa mais de 80% das dormidas na comparação com Vila Nova de Gaia.
- Na categoria Hotelaria, o Porto registou **566.495 dormidas**, contra **123.271** em Vila Nova de Gaia.
- Cinco das dez cidades com mais dormidas pertencem à região do Algarve.
- As dez cidades com maior número de dormidas representam, em conjunto, mais de metade dos registos nacionais.
- Lisboa destaca-se com mais de 1,5 milhões de dormidas no período analisado.

### Hóspedes

- Lisboa, Porto e Albufeira ocupam os três primeiros lugares entre as cidades mais procuradas, tanto por portugueses como por estrangeiros.
- O Reino Unido e os Estados Unidos destacam-se como os principais países de origem dos hóspedes estrangeiros, seguidos por Espanha.
- O Brasil aparece na sexta posição entre os países analisados.
- Reino Unido, Espanha, Alemanha e França representam, em conjunto, aproximadamente **49,5% dos hóspedes estrangeiros**.

### Heatmap — origem dos hóspedes por cidade

A análise cruzada entre as dez cidades mais procuradas pelos estrangeiros e os seis principais países de origem permitiu identificar padrões de preferência que não eram tão evidentes nas análises anteriores.

Entre os resultados observados:

- Lisboa apresenta os maiores volumes de hóspedes na maioria das origens analisadas.
- Albufeira é a cidade preferida dos visitantes do Reino Unido, ficando Lisboa na segunda posição para esse grupo.
- No Porto, Espanha destaca-se como o principal país de origem dos hóspedes.

## 🖼️ Visualizações

### Região do Douro

![Pernoites no Douro](gráficos/pernoites_douro.png)

![Hotelaria no Douro](gráficos/hotelaria_douro.png)

### Dormidas em Portugal

![Top 10 cidades por dormidas](gráficos/top10_pernoites.png)

![Top 10 versus restantes cidades](gráficos/top10_vs_rest.png)

![Dormidas de hóspedes nacionais](gráficos/top10_pt.png)

![Dormidas de hóspedes estrangeiros](gráficos/top10_estrangeiro.png)

### Origem dos hóspedes

![Origem dos hóspedes nas três cidades preferidas](gráficos/origem_top3.png)

![Seis principais países de origem](gráficos/top6_visitantes.png)

![Origem dos hóspedes em Portugal](gráficos/origem_hospedes.png)

![Distribuição dos hóspedes estrangeiros](gráficos/origem_estrangeiros.png)

### Heatmap

![Hóspedes por cidade e país de origem](gráficos/heatmap.png)

## 📁 Estrutura do projeto

```text
turismo_porto/
│
├── data/
│   ├── dormidas.json
│   └── hospedes.json
│
├── gráficos/
│   ├── heatmap.png
│   ├── hotelaria_douro.png
│   ├── origem_estrangeiros.png
│   ├── origem_hospedes.png
│   ├── origem_top3.png
│   ├── pernoites_douro.png
│   ├── top10_estrangeiro.png
│   ├── top10_pernoites.png
│   ├── top10_pt.png
│   ├── top10_vs_rest.png
│   └── top6_visitantes.png
│
├── analises.ipynb
├── .gitignore
└── README.md
```


## 📝 Conclusão

Este projeto permitiu explorar diferentes dimensões do turismo em Portugal através da análise de dados públicos.

A utilização de Pandas possibilitou organizar e cruzar diferentes conjuntos de dados, enquanto Matplotlib, Seaborn e Plotly permitiram transformar os resultados em visualizações de fácil interpretação.

Mais do que identificar as cidades com maior atividade turística, a análise procurou compreender as preferências dos visitantes e as diferenças entre os mercados nacionais e internacionais.

---

**Projeto independente de Data Analytics | Python & Análise de Dados**