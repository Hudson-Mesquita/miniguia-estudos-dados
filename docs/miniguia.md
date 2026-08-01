# Miniguia de Engenharia de Dados

## 1. Introdução

A Engenharia de Dados é a área responsável por projetar, construir e manter
sistemas que coletam, armazenam, transformam e disponibilizam dados para
diferentes formas de consumo.

Esses dados podem ser utilizados em:

- análises de negócio;
- dashboards;
- relatórios;
- aplicações;
- modelos de Machine Learning;
- sistemas operacionais;
- processos de tomada de decisão.

Este miniguia apresenta como Python, Pandas, PySpark, Docker e Databricks podem
se relacionar dentro de um fluxo de Engenharia de Dados.

O objetivo não é tratar as ferramentas como concorrentes diretas, mas
compreender o papel de cada uma em diferentes momentos do desenvolvimento de
um projeto.

---

## 2. Fluxo de referência

Para facilitar o entendimento, será utilizado como exemplo um pipeline que
recebe arquivos de transações diariamente.

Os arquivos possuem informações como:

- identificador do cliente;
- data da transação;
- produto;
- categoria;
- valor;
- região;
- forma de pagamento.

O objetivo do pipeline é:

1. receber os arquivos;
2. validar os dados;
3. remover ou tratar registros inválidos;
4. realizar agregações;
5. armazenar os resultados;
6. disponibilizar os dados para análise.

Em uma fase inicial, esse fluxo pode ser desenvolvido localmente com Python e
Pandas.

Com o aumento do volume, da frequência e da complexidade do processamento,
pode ser necessário utilizar PySpark e uma plataforma como o Databricks.

O Docker pode ser utilizado durante esse processo para tornar o ambiente de
execução mais consistente e reproduzível.

---

## 3. Python na Engenharia de Dados

Python é uma linguagem amplamente utilizada em projetos de dados por possuir
uma sintaxe relativamente acessível e um grande ecossistema de bibliotecas.

Em Engenharia de Dados, Python pode ser utilizado para:

- ler arquivos;
- acessar APIs;
- conectar-se a bancos de dados;
- validar informações;
- transformar dados;
- automatizar tarefas;
- criar pipelines;
- executar testes;
- controlar fluxos de processamento.

Python funciona como uma base comum entre as ferramentas estudadas neste
projeto.

Pandas e PySpark, por exemplo, disponibilizam APIs em Python para manipulação
de dados.

Entretanto, utilizar Python não significa necessariamente que todo o
processamento esteja sendo executado apenas pelo interpretador da linguagem.

No PySpark, o código Python funciona como uma interface para o mecanismo de
processamento do Apache Spark.

---

## 4. Pandas

### 4.1 O que é Pandas?

Pandas é uma biblioteca Python utilizada para manipulação e análise de dados
estruturados.

Sua principal estrutura é o `DataFrame`, que organiza os dados em linhas e
colunas.

Um DataFrame pode ser comparado conceitualmente a uma tabela de banco de dados
ou a uma planilha, embora seu funcionamento e suas possibilidades sejam
diferentes.

Exemplo simples:

```python
import pandas as pd

df = pd.read_csv("transacoes.csv")

df["valor"] = df["valor"].fillna(0)

resultado = (
    df.groupby("categoria")["valor"]
      .sum()
      .reset_index()
)

print(resultado)
```

Nesse exemplo, o Pandas:

1. lê um arquivo CSV;
2. substitui valores ausentes;
3. agrupa as transações por categoria;
4. calcula a soma dos valores.

### 4.2 Quando utilizar Pandas?

Pandas costuma ser adequado para:

- análises exploratórias;
- prototipação;
- pequenos e médios conjuntos de dados;
- transformações locais;
- criação de relatórios;
- validações rápidas;
- desenvolvimento de provas de conceito.

Uma de suas principais vantagens é a facilidade de utilização.

Com poucas linhas de código, é possível realizar filtros, agrupamentos,
junções, agregações e tratamentos de dados.

### 4.3 Limitações do Pandas

O Pandas trabalha principalmente com os recursos de uma única máquina.

Isso significa que o processamento depende de fatores como:

- quantidade de memória RAM;
- capacidade do processador;
- formato dos dados;
- complexidade das operações;
- quantidade de colunas;
- tipos utilizados;
- necessidade de cópias intermediárias.

Não existe um tamanho universal a partir do qual o Pandas deixa de funcionar.

A decisão depende do ambiente e da operação realizada.

Um arquivo relativamente pequeno pode consumir uma quantidade muito maior de
memória depois de ser carregado, convertido e transformado.

Antes de migrar para uma ferramenta distribuída, também podem ser avaliadas
estratégias como:

- selecionar apenas as colunas necessárias;
- utilizar tipos de dados mais eficientes;
- processar arquivos em partes;
- utilizar formatos colunares;
- reduzir cópias intermediárias;
- revisar operações desnecessárias.

---

## 5. PySpark e Apache Spark

### 5.1 O que é Apache Spark?

Apache Spark é um mecanismo de processamento de dados projetado para executar
operações em larga escala.

Ele pode distribuir tarefas entre diferentes núcleos ou máquinas de um
cluster.

O Spark possui componentes e APIs para diferentes tipos de processamento,
incluindo:

- processamento em lote;
- consultas estruturadas;
- streaming;
- Machine Learning;
- processamento distribuído.

### 5.2 O que é PySpark?

PySpark é a interface Python para o Apache Spark.

Por meio dela, o desenvolvedor pode escrever transformações utilizando Python,
enquanto o Spark planeja e executa o processamento.

Exemplo conceitualmente semelhante ao código anterior:

```python
from pyspark.sql import SparkSession
from pyspark.sql import functions as F

spark = SparkSession.builder.appName("Transacoes").getOrCreate()

df = spark.read.csv(
    "transacoes.csv",
    header=True,
    inferSchema=True
)

df = df.fillna({"valor": 0})

resultado = (
    df.groupBy("categoria")
      .agg(F.sum("valor").alias("valor_total"))
)

resultado.show()
```

Embora os códigos de Pandas e PySpark possam parecer semelhantes, o modelo de
execução é diferente.

### 5.3 Lazy evaluation

No Spark, muitas operações são avaliadas de forma preguiçosa.

Isso significa que transformações como:

```python
df.filter(...)
df.select(...)
df.groupBy(...)
```

não precisam ser executadas imediatamente.

O Spark registra essas transformações e cria um plano de execução.

O processamento é iniciado quando uma ação exige o resultado, como:

```python
df.show()
df.count()
df.collect()
df.write(...)
```

Essa estratégia permite que o Spark analise e otimize o conjunto das
transformações antes de executar as tarefas.

### 5.4 Processamento distribuído

Em um ambiente distribuído, os dados podem ser divididos em partições.

Essas partições são processadas em paralelo por diferentes executores.

Um fluxo simplificado pode envolver:

1. o código da aplicação é enviado;
2. o Spark analisa as transformações;
3. um plano de execução é criado;
4. o trabalho é dividido em tarefas;
5. as tarefas são distribuídas;
6. os resultados são combinados ou armazenados.

Esse modelo permite processar volumes que seriam difíceis de tratar em apenas
uma máquina.

Por outro lado, o processamento distribuído também adiciona complexidade.

É necessário considerar:

- particionamento;
- movimentação de dados entre nós;
- serialização;
- configuração de recursos;
- tolerância a falhas;
- monitoramento;
- custos de infraestrutura.

---

## 6. Pandas versus PySpark

| Critério | Pandas | PySpark |
|---|---|---|
| Ambiente principal | Máquina local | Máquina local ou cluster |
| Modelo predominante | Processamento em memória | Processamento distribuído |
| Facilidade inicial | Geralmente mais simples | Exige mais conceitos |
| Escalabilidade | Limitada pelos recursos locais | Pode distribuir o processamento |
| Execução | Normalmente imediata | Utiliza lazy evaluation |
| Prototipação | Muito adequado | Pode adicionar complexidade |
| Grandes volumes | Pode encontrar limitações | Projetado para maior escala |
| Infraestrutura | Mais simples | Pode exigir cluster e configuração |
| Custo operacional | Geralmente menor | Pode ser maior |
| Casos comuns | Exploração e análises locais | Pipelines e processamento distribuído |

A escolha não deve ser baseada apenas no tamanho do arquivo.

Também devem ser considerados:

- tempo de processamento;
- frequência de execução;
- crescimento dos dados;
- capacidade da máquina;
- necessidade de paralelismo;
- custo da infraestrutura;
- conhecimento da equipe;
- facilidade de manutenção;
- necessidade real de distribuição.

Utilizar PySpark para um conjunto pequeno de dados pode aumentar a complexidade
sem oferecer benefício significativo.

Da mesma maneira, insistir em Pandas em um fluxo que cresce continuamente pode
provocar problemas de memória, desempenho e manutenção.

---

## 7. Transição de Pandas para PySpark

Uma migração de Pandas para PySpark pode ocorrer quando:

- os dados deixam de caber confortavelmente na memória;
- o tempo de processamento cresce;
- várias fontes precisam ser processadas em paralelo;
- o pipeline precisa executar em um cluster;
- a frequência de processamento aumenta;
- há necessidade de integração com uma plataforma Spark.

Essa migração não é apenas uma troca de sintaxe.

É necessário revisar:

- o modelo de execução;
- as operações utilizadas;
- o particionamento dos dados;
- as junções;
- as agregações;
- o tratamento de funções Python;
- a movimentação de dados;
- a gravação dos resultados.

### 7.1 Exemplo conceitual

Uma empresa começa processando um arquivo diário de transações com Pandas.

Inicialmente:

- o arquivo é pequeno;
- o processamento leva poucos minutos;
- existe apenas uma fonte;
- o resultado é utilizado em um relatório.

Com o crescimento da empresa:

- vários arquivos são recebidos diariamente;
- os dados passam a ocupar mais memória;
- o tempo de execução aumenta;
- novas fontes são adicionadas;
- o resultado precisa ser disponibilizado rapidamente.

Nesse cenário, a equipe pode avaliar a migração para PySpark.

Antes disso, deve confirmar se o problema realmente exige processamento
distribuído ou se pode ser resolvido com otimizações no fluxo atual.

---

## 8. Pandas API on Spark

A Pandas API on Spark oferece uma interface semelhante à do Pandas, mas utiliza
o Apache Spark como mecanismo de execução.

Ela pode facilitar a adaptação de profissionais familiarizados com Pandas ao
processamento distribuído.

Entretanto, uma sintaxe semelhante não elimina as diferenças de arquitetura.

O desenvolvedor ainda precisa compreender:

- lazy evaluation;
- particionamento;
- movimentação de dados;
- operações custosas;
- execução distribuída;
- diferenças de comportamento entre as APIs.

A ferramenta pode atuar como uma ponte, mas não substitui o entendimento do
funcionamento do Spark.

---

## 9. Docker

### 9.1 O que é Docker?

Docker é uma tecnologia utilizada para empacotar aplicações e suas
dependências em contêineres.

Um contêiner pode incluir:

- código da aplicação;
- bibliotecas;
- versões específicas;
- variáveis;
- configurações;
- comandos de inicialização.

Isso ajuda a reduzir diferenças entre ambientes.

### 9.2 Imagem e contêiner

Uma imagem é um modelo utilizado para criar contêineres.

O contêiner é uma instância executada a partir dessa imagem.

Uma analogia simplificada seria:

- imagem: receita ou molde;
- contêiner: execução concreta dessa receita.

Uma mesma imagem pode ser utilizada para criar vários contêineres.

### 9.3 Dockerfile

O `Dockerfile` descreve como uma imagem deve ser construída.

Exemplo simplificado:

```dockerfile
FROM python:3.12-slim

WORKDIR /app

COPY requirements.txt .

RUN pip install --no-cache-dir -r requirements.txt

COPY . .

CMD ["python", "pipeline.py"]
```

Esse arquivo define:

1. a imagem base;
2. o diretório de trabalho;
3. as dependências;
4. os arquivos da aplicação;
5. o comando de execução.

### 9.4 Docker em projetos de dados

Em Engenharia de Dados, Docker pode ser utilizado para:

- padronizar versões de bibliotecas;
- reproduzir ambientes;
- facilitar testes;
- executar serviços localmente;
- compartilhar configurações com a equipe;
- evitar diferenças entre máquinas;
- montar laboratórios de estudo;
- executar bancos, notebooks e ferramentas auxiliares.

O Docker não torna automaticamente um pipeline distribuído ou escalável.

Ele resolve principalmente problemas relacionados ao ambiente de execução e ao
empacotamento da aplicação.

### 9.5 Docker Compose

Docker Compose permite definir e executar vários serviços relacionados.

Um laboratório local pode conter:

- um serviço Python;
- um banco PostgreSQL;
- um Spark Master;
- um ou mais Spark Workers;
- um Jupyter Notebook.

Esses serviços podem ser definidos em um arquivo YAML.

Exemplo conceitual:

```yaml
services:
  app:
    build: .
    volumes:
      - ./dados:/app/dados

  banco:
    image: postgres
    environment:
      POSTGRES_PASSWORD: exemplo
```

Em um projeto real, senhas e informações sensíveis não devem ser armazenadas
diretamente no arquivo versionado.

---

## 10. Databricks

### 10.1 O que é Databricks?

Databricks é uma plataforma de dados e inteligência artificial baseada em
cloud.

Ela fornece recursos para desenvolvimento, processamento, armazenamento,
governança e colaboração.

A plataforma possui forte integração com o ecossistema Apache Spark.

Databricks não é sinônimo de Spark.

O Spark é um mecanismo de processamento.

O Databricks é uma plataforma que oferece o Spark junto de diversos outros
recursos de gerenciamento e colaboração.

### 10.2 Recursos utilizados em um fluxo de dados

Um projeto no Databricks pode utilizar:

- notebooks;
- jobs;
- clusters ou computação serverless;
- tabelas;
- armazenamento em data lake;
- pipelines;
- controle de acesso;
- catálogo de dados;
- integração com Git;
- monitoramento de execuções.

As funcionalidades disponíveis podem variar de acordo com a configuração, o
provedor de cloud e o plano utilizado.

### 10.3 Arquitetura Lakehouse

O conceito de lakehouse busca reunir características de data lakes e data
warehouses.

Um data lake permite armazenar grandes volumes de dados em diferentes formatos.

Um data warehouse normalmente fornece estruturas mais controladas para
consultas analíticas.

A abordagem lakehouse procura combinar:

- armazenamento flexível;
- processamento escalável;
- tabelas confiáveis;
- governança;
- consultas analíticas;
- integração com ciência de dados e Machine Learning.

### 10.4 Arquitetura medalhão

Uma forma comum de organizar os dados é utilizar camadas de qualidade
progressiva.

#### Bronze

Contém dados próximos de seu formato original.

Pode preservar informações brutas para auditoria, reprocessamento e
rastreabilidade.

#### Silver

Contém dados limpos, padronizados, validados ou integrados.

Nessa etapa podem ocorrer:

- correção de tipos;
- remoção de duplicidades;
- validação de registros;
- aplicação de regras de negócio;
- integração entre fontes.

#### Gold

Contém dados preparados para consumo.

Pode incluir:

- indicadores;
- agregações;
- tabelas analíticas;
- resultados para dashboards;
- conjuntos de dados de negócio.

Essa arquitetura não deve ser tratada como uma regra obrigatória para todos os
projetos.

Ela é uma estratégia de organização que deve ser adaptada ao contexto.

---

## 11. Como as ferramentas se relacionam

Considerando o pipeline de transações utilizado como exemplo, o fluxo poderia
evoluir da seguinte maneira:

### Etapa 1 — Prototipação local

Python e Pandas são utilizados para:

- entender os dados;
- testar regras;
- validar colunas;
- realizar agregações;
- criar uma primeira versão do processamento.

### Etapa 2 — Reprodução do ambiente

Docker é utilizado para:

- fixar versões;
- instalar dependências;
- empacotar o pipeline;
- facilitar a execução em diferentes máquinas.

### Etapa 3 — Crescimento do processamento

PySpark é avaliado quando:

- o volume cresce;
- o tempo de processamento aumenta;
- o paralelismo se torna necessário;
- existe uma infraestrutura distribuída disponível.

### Etapa 4 — Execução em plataforma

Databricks pode ser utilizado para:

- executar código Spark;
- organizar jobs;
- colaborar em notebooks;
- armazenar e consultar dados;
- aplicar governança;
- monitorar os pipelines.

Fluxo resumido:

```text
Fontes de dados
      |
      v
Python e Pandas
Prototipação e validação
      |
      v
Docker
Reprodução do ambiente
      |
      v
PySpark
Processamento distribuído
      |
      v
Databricks
Execução, armazenamento, colaboração e governança
      |
      v
Dashboards, análises e aplicações
```

Essa sequência é apenas um exemplo.

Nem todo projeto precisa utilizar todas as ferramentas.

Um pipeline pequeno pode funcionar adequadamente apenas com Python e Pandas.

Outro projeto pode ser desenvolvido diretamente com PySpark no Databricks.

O desenho da solução deve ser orientado pelo problema, e não pela obrigação de
utilizar uma tecnologia específica.

---

## 12. Boas práticas de decisão

Antes de escolher uma ferramenta, é importante responder:

1. Qual é o volume atual dos dados?
2. Qual é o crescimento esperado?
3. Quanto tempo o processamento pode levar?
4. Os dados cabem confortavelmente na memória?
5. A execução será local ou distribuída?
6. Com qual frequência o pipeline será executado?
7. A equipe possui experiência com a ferramenta?
8. Qual será o custo da infraestrutura?
9. Como o projeto será testado e monitorado?
10. A complexidade adicionada é realmente necessária?

A melhor ferramenta não é necessariamente a mais poderosa.

É aquela que resolve o problema de forma confiável, compreensível e
sustentável.

---

## 13. Glossário

### Apache Arrow

Formato e conjunto de tecnologias voltados à representação eficiente de dados
em memória e à troca de dados entre diferentes sistemas.

### Apache Spark

Mecanismo de processamento de dados que pode executar tarefas de forma
distribuída.

### Cluster

Conjunto de recursos computacionais utilizados de maneira coordenada.

### Contêiner

Ambiente isolado utilizado para executar uma aplicação e suas dependências.

### DataFrame

Estrutura de dados organizada em linhas e colunas.

### Data lake

Ambiente utilizado para armazenar grandes volumes de dados em diferentes
formatos.

### Data warehouse

Sistema voltado ao armazenamento e à consulta de dados estruturados para
análise.

### Databricks

Plataforma de dados baseada em cloud, com integração ao ecossistema Spark.

### Dockerfile

Arquivo que descreve as etapas utilizadas para construir uma imagem Docker.

### Driver

Componente responsável por coordenar a execução de uma aplicação Spark.

### Executor

Processo responsável por executar tarefas e armazenar dados durante uma
aplicação Spark.

### Imagem Docker

Modelo imutável utilizado para criar contêineres.

### Lakehouse

Abordagem que procura combinar características de data lakes e data
warehouses.

### Lazy evaluation

Estratégia em que operações são registradas e executadas apenas quando o
resultado é solicitado.

### Pandas

Biblioteca Python para manipulação e análise de dados.

### Partição

Divisão lógica dos dados utilizada para distribuir ou paralelizar o
processamento.

### Pipeline de dados

Conjunto de etapas responsáveis por movimentar e transformar dados.

### PySpark

Interface Python para o Apache Spark.

### Spark Master

Componente de um cluster Spark Standalone que coordena os recursos disponíveis.

### Spark Worker

Componente que disponibiliza recursos computacionais para a execução de
aplicações em um cluster Spark Standalone.

---

## 14. Prompts reutilizáveis

### Comparação entre ferramentas

> Compare Pandas e PySpark considerando modelo de execução, uso de memória,
> escalabilidade, custo operacional, facilidade de desenvolvimento e cenários
> de utilização. Não utilize apenas o tamanho do arquivo como critério.

### Escolha de tecnologia

> Considere um pipeline com as seguintes características: [descrever cenário].
> Analise se Pandas ou PySpark seria mais adequado. Apresente os fatores que
> influenciam a decisão, os riscos e as informações que ainda precisariam ser
> coletadas.

### Docker

> Explique como o Docker poderia tornar este projeto de dados reproduzível.
> Diferencie imagem, contêiner, Dockerfile, volume, rede e Docker Compose.

### Arquitetura

> Organize o fluxo descrito em fontes de dados, ingestão, armazenamento,
> transformação, disponibilização e consumo. Indique onde cada tecnologia
> participa e não inclua ferramentas que não sejam necessárias.

### Revisão crítica

> Analise esta explicação e identifique simplificações, generalizações, limites
> numéricos sem contexto e afirmações que precisam ser validadas diretamente nas
> fontes.

### Exercícios

> Crie cinco cenários de Engenharia de Dados nos quais seja necessário escolher
> entre Pandas, PySpark, Docker e Databricks. Não apresente as respostas
> inicialmente. Após minhas escolhas, avalie cada decisão com base nas fontes.

---

## 15. Principais aprendizados

As ferramentas estudadas cumprem papéis diferentes.

Pandas é adequado para análise, prototipação e processamento local.

PySpark fornece uma interface Python para o processamento distribuído com
Apache Spark.

Docker contribui para a reprodução e padronização dos ambientes.

Databricks fornece uma plataforma para desenvolvimento, processamento,
armazenamento, colaboração e governança de dados em cloud.

A transição de uma ferramenta para outra não deve ocorrer apenas porque uma
tecnologia é mais moderna ou popular.

Decisões de arquitetura devem considerar:

- problema;
- escala;
- custo;
- infraestrutura;
- manutenção;
- conhecimento da equipe;
- confiabilidade;
- evolução esperada.

O NotebookLM contribuiu para organizar as fontes, comparar conceitos e gerar
explicações estruturadas.

Entretanto, as respostas produzidas precisaram ser avaliadas criticamente,
principalmente quando apresentavam números rígidos, simplificações ou
informações além do escopo solicitado.

---

## 16. Referências

As fontes utilizadas na construção deste miniguia estão documentadas em:

[Curadoria de fontes](./curadoria-de-fontes.md)

Os testes de prompts estão registrados em:

[Engenharia de prompts](./engenharia-de-prompts.md)

As dificuldades e limitações encontradas estão registradas em:

[Cicatrizes e limitações](./cicatrizes-e-limitacoes.md)
