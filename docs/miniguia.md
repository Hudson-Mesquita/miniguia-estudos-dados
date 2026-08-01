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

# 3. Python na Engenharia de Dados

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

# 4. Pandas

## 4.1 O que é Pandas?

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
