# Curadoria de Fontes

## 1. Objetivo da curadoria

A curadoria foi realizada com o objetivo de reunir materiais que permitam
compreender como Python, Pandas, PySpark, Docker e Databricks se relacionam
dentro de um fluxo de Engenharia de Dados.

As fontes foram selecionadas considerando os seguintes critérios:

- autoridade e confiabilidade;
- relevância para o tema;
- complementaridade entre teoria e prática;
- presença de exemplos técnicos;
- aplicabilidade em um pipeline de dados;
- possibilidade de comparação entre diferentes abordagens.

As fontes foram divididas em principais e complementares. As fontes principais
fornecem a base conceitual e técnica do estudo. As fontes complementares
apresentam exemplos práticos, comparações e explicações adicionais.

---

## 2. Fontes principais

### 2.1 Fundamentals of Data Engineering

- **Título:** Fundamentals of Data Engineering: Plan and Build Robust Data Systems
- **Autores:** Joe Reis e Matt Housley
- **Editora:** O'Reilly Media
- **Ano:** 2022
- **Tipo:** Livro
- **Área:** Fundamentos e arquitetura de Engenharia de Dados

#### Motivo da escolha

O livro foi escolhido como principal base conceitual do projeto por apresentar
o ciclo de vida da Engenharia de Dados e as principais preocupações envolvidas
na construção de sistemas de dados robustos.

#### Contribuição para o estudo

A fonte será utilizada para compreender onde ferramentas como Pandas, PySpark,
Docker e Databricks se encaixam dentro do ciclo de vida dos dados, evitando que
as tecnologias sejam estudadas de maneira isolada.

#### Limitações

O livro possui foco maior em princípios, arquiteturas e decisões de engenharia
do que em tutoriais detalhados sobre ferramentas específicas.

---

### 2.2 Pandas — Scaling to Large Datasets

- **Organização:** Pandas
- **Tipo:** Documentação oficial
- **Link:** https://pandas.pydata.org/docs/user_guide/scale.html
- **Área:** Processamento local e escalabilidade

#### Motivo da escolha

A documentação apresenta as limitações e estratégias relacionadas à utilização
do Pandas com conjuntos de dados maiores que a memória disponível.

#### Contribuição para o estudo

Será utilizada para identificar os cenários nos quais o Pandas é adequado e os
casos em que pode ser necessário adotar uma ferramenta de processamento
distribuído.

---

### 2.3 PySpark — Getting Started

- **Organização:** Apache Spark
- **Tipo:** Documentação oficial
- **Link:** https://spark.apache.org/docs/latest/api/python/getting_started/index.html
- **Área:** Processamento distribuído

#### Motivo da escolha

A documentação oficial fornece a base necessária para compreender a API
PySpark e o processamento distribuído com Apache Spark.

#### Contribuição para o estudo

Será utilizada para estudar DataFrames, transformações, ações, execução lazy e
distribuição do processamento.

---

### 2.4 Docker — Get Started

- **Organização:** Docker
- **Tipo:** Documentação oficial
- **Link:** https://docs.docker.com/get-started/
- **Área:** Contêineres e reprodução de ambientes

#### Motivo da escolha

A fonte apresenta os conceitos fundamentais de imagens, contêineres,
Dockerfiles e execução de aplicações em ambientes isolados.

#### Contribuição para o estudo

Será utilizada para compreender como o Docker pode garantir que um pipeline
Python seja executado de maneira consistente em diferentes ambientes.

---

### 2.5 Databricks Reference Architectures

- **Organização:** Databricks
- **Tipo:** Documentação oficial
- **Link:** https://docs.databricks.com/aws/en/lakehouse-architecture/reference
- **Área:** Arquitetura de plataformas de dados

#### Motivo da escolha

A fonte apresenta arquiteturas de referência envolvendo ingestão,
armazenamento, transformação, processamento, governança e consumo de dados.

#### Contribuição para o estudo

Será utilizada para relacionar os estudos locais de Pandas, PySpark e Docker
com uma plataforma de dados executada em cloud.

---

## 3. Fontes complementares

### 3.1 Conversão entre Pandas e PySpark no Databricks

- **Link:** https://docs.databricks.com/aws/en/pandas/pyspark-pandas-conversion
- **Tipo:** Documentação oficial
- **Finalidade:** compreender a conversão entre DataFrames Pandas e PySpark por
  meio do Apache Arrow.

### 3.2 Pandas API on Spark

- **Link:** https://spark.apache.org/docs/latest/api/python/getting_started/quickstart_ps.html
- **Tipo:** Documentação oficial
- **Finalidade:** estudar uma API semelhante ao Pandas executada sobre o Spark.

### 3.3 Docker for Data Engineers

- **Link:** https://dataskew.io/blog/docker-for-data-engineers/
- **Tipo:** Artigo técnico
- **Finalidade:** observar exemplos de Dockerfiles e práticas de
  conteinerização aplicadas a pipelines Python.

### 3.4 Spark Cluster com Docker Compose

- **Link:** https://levelup.gitconnected.com/how-to-run-apache-spark-cluster-master-worker-using-docker-compose-2a9fc2389dac
- **Tipo:** Tutorial prático
- **Finalidade:** compreender a criação de um ambiente local com Spark Master,
  Workers e Jupyter utilizando Docker Compose.

### 3.5 Apache Spark Deep Dive

- **Link:** https://medium.com/@amannandan519/apache-spark-the-complete-deep-dive-ddd3d82ba5d7
- **Tipo:** Artigo de aprofundamento
- **Finalidade:** complementar o estudo sobre arquitetura interna, execução,
  particionamento, joins, memória e otimização do Spark.

### 3.6 Pandas versus PySpark

- **Link:** https://www.cloudthat.com/resources/blog/comparing-pandas-and-pyspark-for-scalable-data-workflows
- **Tipo:** Artigo comparativo
- **Finalidade:** fornecer uma comparação introdutória entre processamento local
  e distribuído.

### 3.7 Docker Tutorial for Beginners

- **Link:** https://www.youtube.com/watch?v=3c-iBn73dDE
- **Tipo:** Vídeo
- **Finalidade:** reforçar visualmente os conceitos fundamentais do Docker.

---

## 4. Estratégia de utilização

As fontes não serão necessariamente utilizadas simultaneamente em todas as
consultas. Para cada conjunto de prompts, serão selecionadas apenas as fontes
relacionadas ao tema analisado.

Exemplos:

- Pandas e PySpark para comparações de escalabilidade;
- Docker e Docker Compose para reprodução de ambientes;
- PySpark e Databricks para processamento distribuído em cloud;
- livro e arquiteturas de referência para questões conceituais.

Essa separação tem como objetivo reduzir respostas genéricas e facilitar a
identificação das fontes utilizadas pelo Gemini Notebook.

---

## 5. Critérios de confiabilidade

As documentações oficiais serão consideradas fontes de maior autoridade para
questões técnicas.

Artigos, blogs e vídeos serão utilizados como fontes complementares e suas
afirmações mais importantes serão comparadas com a documentação oficial.

Também serão registradas possíveis divergências, informações desatualizadas,
limitações das fontes e dificuldades encontradas durante as consultas.
