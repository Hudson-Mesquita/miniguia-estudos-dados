# Engenharia de Prompts

## 1. Objetivo

Este documento registra os prompts utilizados durante o desenvolvimento do
miniguia, as respostas obtidas no NotebookLM, os ajustes realizados e os
aprendizados gerados durante o processo.

O objetivo não é apenas armazenar perguntas e respostas, mas analisar como
diferentes formulações influenciam:

- a profundidade das explicações;
- a precisão técnica;
- a utilização das fontes;
- a organização das respostas;
- a geração de exemplos práticos;
- a identificação de relações entre as tecnologias estudadas.

Os testes serão realizados principalmente com conteúdos relacionados a Python,
Pandas, PySpark, Apache Spark, Docker e Databricks.

---

## 2. Estratégia utilizada

Os prompts foram organizados em diferentes categorias:

1. compreensão de conceitos;
2. comparação entre tecnologias;
3. aplicação prática;
4. análise de arquiteturas;
5. geração de exercícios;
6. revisão e validação das respostas.

Sempre que possível, foram selecionadas apenas as fontes diretamente
relacionadas ao assunto da pergunta.

Essa estratégia busca evitar que o NotebookLM produza respostas excessivamente
genéricas ao consultar simultaneamente um grande número de documentos.

---

## 3. Critérios de avaliação

As respostas geradas serão avaliadas considerando os seguintes critérios:

| Critério | Pergunta de avaliação |
|---|---|
| Clareza | A explicação pode ser compreendida por alguém que está aprendendo o assunto? |
| Precisão | Os conceitos técnicos foram apresentados corretamente? |
| Profundidade | A resposta ultrapassou uma definição superficial? |
| Uso das fontes | As afirmações foram fundamentadas nas fontes selecionadas? |
| Aplicabilidade | Foram apresentados exemplos ou cenários práticos? |
| Organização | A resposta foi estruturada de maneira lógica? |
| Limitações | A IA reconheceu situações em que não havia informações suficientes? |

---

# 4. Registro dos testes

## P01 — Diferenças entre Pandas e PySpark

### Objetivo

Comparar Pandas e PySpark, identificando suas diferenças de arquitetura,
execução, escalabilidade e cenários de utilização.

### Fontes selecionadas

- Fundamentals of Data Engineering;
- documentação oficial do Pandas;
- documentação oficial do PySpark;
- arquitetura de referência do Databricks.

### Prompt inicial

> explique pandas e pyspark.

### Resultado obtido

> Pandas e PySpark são as bibliotecas de processamento de dados mais fundamentais no ecossistema Python,
> mas foram construídas para escalas e arquiteturas de computação drasticamente diferentes
> O Pandas é uma biblioteca de código aberto projetada para manipulação e análise de dados
> estruturados em uma única máquina.
>
> O PySpark é a interface Python para o Apache Spark, um motor de análise unificado projetado para processamento de dados em larga escala através de clusters de computadores.
> A escolha entre as duas ferramentas depende essencialmente do volume de dados e da infraestrutura disponível.

### Avaliação

- **Pontos positivos:** Simples, rápido e enxuto
- **Pontos ausentes:** Falta de profundidade nos conceitos
- **Conceitos que ficaram genéricos:** explicação mais profunda em conceitos da extensão real em uso direto para comparação
- **Fontes citadas pelo NotebookLM:** https://spark.apache.org/pandas-on-spark/, https://spark.apache.org/docs/latest/api/python/getting_started/quickstart_ps.html etc...

### Possível refinamento

> Explique o papel específico de cada tecnologia em um pipeline, cite exemplos como volume, memória e execução e qual o papel indicado para cada uma em sua respectiva situação-conceito em uma tabela.

### Aprendizado do teste

> Conceitos abstratos levam a respostas abstratas, é necessário refinar a pergunta para citar exemplos, colocar mais fontes de apoio a estudos e levantar as ideias

---

## P02 — Relação entre as tecnologias

### Objetivo

Compreender como as tecnologias selecionadas se relacionam dentro de um fluxo de
Engenharia de Dados.

### Fontes selecionadas

- Fundamentals of Data Engineering;
- documentação oficial do Pandas;
- documentação oficial do PySpark;
- documentação oficial do Docker;
- arquitetura de referência do Databricks.

### Prompt inicial

> Com base apenas nas fontes selecionadas, explique como Python, Pandas,
> PySpark, Docker e Databricks podem se relacionar dentro de um mesmo fluxo de
> Engenharia de Dados. Organize a resposta seguindo a evolução de um projeto
> local até sua execução em uma plataforma de dados escalável.

### Resultado obtido

> Com base nas fontes fornecidas, a integração entre Python, Pandas, PySpark, Docker e Databricks em um fluxo de engenharia de dados reflete uma jornada que vai da experimentação local até a escala industrial em nuvem. **Python** atua como a linguagem fundamental, servindo de "cola" para todas as outras ferramentas.
>
> Abaixo, o fluxo é organizado seguindo a evolução natural de um projeto:
>
> ### 1. Desenvolvimento Local e Prototipagem (Pandas e Python)
> O ciclo de vida geralmente começa com o engenheiro de dados utilizando **Python** para realizar análises exploratórias (EDA) e prototipagem rápida.
> *   **Papel do Pandas:** É a ferramenta de escolha para manipular conjuntos de dados de pequeno a médio porte (tipicamente até 1-2 GB) que cabem na memória RAM de uma única máquina.
> *   **Limitação:** O Pandas opera de forma síncrona e em thread única, tornando-se ineficiente quando o volume de dados se aproxima dos limites físicos do hardware local.
>
> ### 2. Consistência de Ambiente e Simulação de Escala (Docker)
> Para evitar o problema clássico do "funciona na minha máquina", o projeto é encapsulado em contêineres **Docker**.
> *   **Papel do Docker:** Ele cria ambientes isolados e leves que empacotam o código, dependências e configurações.
> *   **Orquestração Local:** Utiliza-se o **Docker Compose** para subir instantaneamente todo um laboratório de engenharia local, incluindo bancos de dados (como PostgreSQL) e até clusters **Spark Standalone** com nós mestre e trabalhadores para testar a natureza distribuída das aplicações antes do deploy real.
>
> ### 3. Transição para Processamento Distribuído (PySpark)
> Quando o volume de dados ultrapassa a barreira de 10 GB ou exige processamento em larga escala, a lógica desenvolvida em Pandas é migrada para o **PySpark**.
> *   **Papel do PySpark:** É a interface Python para o Apache Spark, permitindo o processamento paralelo em clusters. Ele utiliza a **avaliação preguiçosa (lazy evaluation)**, criando um plano de execução otimizado (DAG) que só é processado fisicamente quando uma ação é disparada.
> *   **Ponte entre Ferramentas:** A **Pandas API on Spark** permite que o engenheiro utilize a sintaxe familiar do Pandas para manipular dados distribuídos, facilitando essa transição de escala. Além disso, o **Apache Arrow** é usado para otimizar a troca de dados entre os processos JVM e Python.
>
> ### 4. Execução Escalável e Governança em Produção (Databricks)
> Para a execução final em nível corporativo, o pipeline é implantado no **Databricks**, uma plataforma de *lakehouse* baseada em nuvem otimizada para o Spark.
> *   **Arquitetura de Medalhão:** No Databricks, os dados são organizados em camadas de qualidade crescente: **Bronze** (dados brutos), **Prata** (dados limpos e validados) e **Ouro** (dados agregados para BI e ML).
> *   **Governança e DevOps:** O **Unity Catalog** centraliza a governança de dados e IA, gerenciando acessos e linhagem. A implantação e automação de todo esse ecossistema (incluindo jobs e pipelines DLT) são feitas de forma declarativa através de **Declarative Automation Bundles (DABs)**, permitindo práticas rigorosas de CI/CD integradas ao Git da empresa.

### Avaliação

- **Pontos positivos:** Resposta enxuta, rápida e prática
- **Pontos ausentes:** aprofundamento específico
- **Possíveis simplificações incorretas:** Docker, falta de exemplificação para melhor compreensão da ferramenta
- **Fontes utilizadas:** Fundamentals of Data Engineering (book), https://spark.apache.org/pandas-on-spark/...

### Refinamento do prompt

> Explique o papel específico de cada tecnologia em um pipeline que recebe
> arquivos CSV, realiza limpeza e agregações, precisa crescer para volumes
> maiores e deve ser executado de forma reproduzível. Diferencie claramente
> prototipação, processamento distribuído, reprodução de ambiente e execução
> em cloud.

### Aprendizado do teste

> Após a comparação, fica mais claro exemplificando na prática, como cada ferramenta integra o fluxo total de engenharia de dados.

---

# Aplicações extras futuras:

## P03 — Migração de Pandas para PySpark

### Objetivo

Explorar os fatores envolvidos na evolução de uma solução local para uma
solução distribuída.

### Prompt inicial

> Crie um exemplo conceitual no qual uma análise inicialmente desenvolvida com
> Pandas precise ser migrada para PySpark. Explique os motivos da migração e as
> principais mudanças necessárias.

### Resultado obtido

> Preencher após a execução.

### Possível refinamento

> Considere um pipeline que processa arquivos de transações diariamente. A
> solução inicial foi desenvolvida em Pandas, mas o volume de dados e o tempo de
> processamento aumentaram.
>
> Explique:
>
> - quais métricas deveriam ser analisadas antes da migração;
> - quais operações precisariam ser reescritas;
> - quais diferenças existem entre execução imediata e lazy evaluation;
> - quais problemas de particionamento podem surgir;
> - quais custos operacionais o PySpark adiciona;
> - em quais situações a migração não seria necessária.

### Avaliação

> Preencher após a execução.

---

## P04 — Apache Spark, PySpark e Databricks

### Objetivo

Evitar que Apache Spark, PySpark e Databricks sejam tratados como termos
equivalentes.

### Fontes selecionadas

- documentação oficial do Apache Spark;
- documentação oficial do PySpark;
- documentação e arquitetura de referência do Databricks;
- artigo de aprofundamento sobre Apache Spark.

### Prompt inicial

> Explique as diferenças entre Apache Spark, PySpark e Databricks.

### Resultado obtido

> Preencher após a execução.

### Refinamento do prompt

> Explique separadamente o que são Apache Spark, PySpark e Databricks.
>
> Para cada item, informe:
>
> - sua função;
> - sua relação com os outros dois;
> - o que ele fornece;
> - o que ele não fornece;
> - um exemplo de utilização.
>
> Finalize com uma analogia, mas deixe claro quais partes da analogia são apenas
> simplificações didáticas.

### Aprendizado do teste

> Preencher após a execução.

---

## P05 — Docker aplicado à Engenharia de Dados

### Objetivo

Compreender quais problemas o Docker resolve em um projeto de dados.

### Fontes selecionadas

- documentação oficial do Docker;
- Docker Compose Getting Started;
- Docker for Data Engineers;
- tutorial de Spark com Docker Compose;
- vídeo introdutório sobre Docker.

### Prompt inicial

> Explique como o Docker pode ser utilizado em projetos de Engenharia de Dados.

### Resultado obtido

> Preencher após a execução.

### Refinamento do prompt

> Considere um pipeline Python que utiliza Pandas, PySpark e bibliotecas com
> versões específicas.
>
> Explique:
>
> 1. quais problemas de ambiente podem ocorrer sem Docker;
> 2. como uma imagem e um contêiner ajudam a resolver esses problemas;
> 3. qual é a função do Dockerfile;
> 4. quando o Docker Compose pode ser necessário;
> 5. como volumes, redes e variáveis de ambiente podem ser utilizados;
> 6. quais problemas o Docker não resolve.
>
> Inclua um exemplo conceitual de estrutura de projeto, sem inventar comandos
> que não estejam fundamentados nas fontes.

### Aprendizado do teste

> Preencher após comparar as respostas.

---

## P06 — Cluster Spark com Docker Compose

### Objetivo

Entender a função dos componentes de um ambiente Spark distribuído executado
localmente.

### Prompt inicial

> Com base nas fontes selecionadas, explique como um cluster Apache Spark pode
> ser executado com Docker Compose.

### Refinamento do prompt

> Explique a função dos seguintes componentes em um ambiente Spark construído
> com Docker Compose:
>
> - Spark Master;
> - Spark Worker;
> - Driver;
> - Executor;
> - Jupyter Notebook;
> - rede entre os contêineres;
> - volumes compartilhados.
>
> Depois, descreva o fluxo de execução de um job desde seu envio até o
> processamento das tarefas. Diferencie claramente componentes do Docker de
> componentes do Spark.

### Resultado e avaliação

> Preencher após a execução.

---

## P07 — Arquitetura Lakehouse no Databricks

### Objetivo

Relacionar ferramentas estudadas localmente com uma arquitetura de dados em
cloud.

### Fontes selecionadas

- Databricks Reference Architecture;
- Fundamentals of Data Engineering;
- documentação do PySpark;
- documentação sobre conversão entre Pandas e PySpark.

### Prompt inicial

> Explique a arquitetura Lakehouse apresentada nas fontes do Databricks.

### Refinamento do prompt

> Analise a arquitetura de referência do Databricks seguindo as etapas:
>
> 1. fontes de dados;
> 2. ingestão;
> 3. armazenamento;
> 4. processamento e transformação;
> 5. governança;
> 6. disponibilização;
> 7. consumo e análise.
>
> Explique onde Pandas e PySpark poderiam aparecer nessa arquitetura e em quais
> etapas o Docker teria participação direta, indireta ou nenhuma participação.
> Não force a presença de uma tecnologia caso ela não seja necessária.

### Resultado e avaliação

> Preencher após a execução.

---

## P08 — Identificação de erros conceituais

### Objetivo

Utilizar a IA não apenas para explicar conteúdos, mas também para revisar o
entendimento adquirido.

### Prompt

> Com base nas fontes selecionadas, apresente dez afirmações sobre Pandas,
> PySpark, Docker, Apache Spark e Databricks. Algumas afirmações devem estar
> corretas e outras devem conter erros conceituais comuns.
>
> Não revele inicialmente quais estão corretas. Aguarde minhas respostas e
> depois avalie cada uma, citando as fontes que justificam a correção.

### Resultado e avaliação

> Preencher após realizar a atividade.

---

## P09 — Geração de perguntas de revisão

### Objetivo

Produzir exercícios reutilizáveis para revisões futuras.

### Prompt

> Gere dez perguntas de revisão sobre os conteúdos presentes nas fontes.
>
> Divida as perguntas em três níveis:
>
> - introdutório;
> - intermediário;
> - aplicado.
>
> Evite perguntas que possam ser respondidas apenas com definições decoradas.
> Inclua cenários que exijam escolher entre Pandas, PySpark, Docker e
> Databricks. Apresente as respostas em uma seção separada.

### Resultado e avaliação

> Preencher após a execução.

---

## P10 — Validação do miniguia

### Objetivo

Verificar se o conteúdo final está tecnicamente consistente com as fontes.

### Prompt

> Analise o miniguia produzido e identifique:
>
> - afirmações que não estejam fundamentadas nas fontes;
> - conceitos apresentados de forma excessivamente simplificada;
> - possíveis erros técnicos;
> - contradições entre seções;
> - tópicos importantes que não foram abordados;
> - trechos que deveriam receber referências adicionais.
>
> Não reescreva todo o material. Apresente os problemas encontrados, explique
> por que são problemas e sugira correções pontuais.

### Resultado e avaliação

> Este prompt será executado após a conclusão da primeira versão do miniguia.

---

# 5. Modelo para novos experimentos

Os próximos testes poderão ser documentados utilizando o seguinte modelo:

## PXX — Nome do experimento

### Objetivo

Descrição do conhecimento ou comportamento que está sendo testado.

### Fontes selecionadas

- Fonte 1;
- Fonte 2;
- Fonte 3.

### Prompt inicial

> Texto enviado ao NotebookLM.

### Resumo da resposta

Descrição resumida da resposta obtida.

### Avaliação crítica

- O que foi explicado corretamente:
- O que ficou superficial:
- O que não foi fundamentado:
- Quais fontes foram citadas:
- Quais dúvidas permaneceram:

### Prompt refinado

> Nova versão do prompt.

### Diferenças observadas

Descrição das diferenças entre a primeira resposta e a resposta refinada.

### Aprendizado

Conclusão obtida a partir do experimento.

---

# 6. Boas práticas identificadas

Durante os testes, serão observadas as seguintes práticas:

- definir claramente o objetivo da pergunta;
- selecionar apenas as fontes relevantes;
- informar o formato esperado da resposta;
- solicitar critérios específicos de comparação;
- fornecer um cenário concreto;
- pedir que limitações e custos também sejam apresentados;
- solicitar a diferenciação entre conceitos semelhantes;
- evitar perguntas excessivamente amplas;
- verificar as citações apresentadas;
- comparar respostas da IA com a documentação oficial.

---

# 7. Conclusão provisória

A qualidade de uma resposta não depende apenas da quantidade de fontes
disponíveis. A seleção das fontes, a especificidade do cenário e os critérios
definidos no prompt influenciam diretamente a profundidade e a utilidade do
resultado.

Esta conclusão será atualizada após a execução dos experimentos registrados
neste documento.
