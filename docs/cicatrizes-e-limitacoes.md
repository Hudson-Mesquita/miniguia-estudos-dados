# Cicatrizes e Limitações

## 1. Objetivo

Este documento registra as dificuldades, limitações e possíveis inconsistências
observadas durante a utilização do NotebookLM como ferramenta de aprendizagem
sobre Engenharia de Dados.

O termo "cicatrizes" representa os problemas encontrados durante o processo,
os ajustes realizados nos prompts e os aprendizados obtidos após a análise
crítica das respostas.

O objetivo não é apenas destacar erros da ferramenta, mas compreender como a
qualidade das fontes, a formulação das perguntas e a validação humana
influenciam o resultado produzido pela inteligência artificial.

---

## 2. Prompts genéricos geram respostas genéricas

### Problema observado

No primeiro experimento, foi utilizado o seguinte prompt:

> Explique Pandas e PySpark.

A resposta apresentou definições corretas e objetivas, mas não aprofundou
aspectos como:

- modelo de execução;
- utilização de memória;
- processamento local ou distribuído;
- facilidade de desenvolvimento;
- custos operacionais;
- cenários de escolha;
- limitações de cada ferramenta.

### Possível causa

O prompt não indicava:

- o nível de profundidade esperado;
- quais critérios deveriam ser comparados;
- o formato da resposta;
- um cenário prático;
- o objetivo final da comparação.

Dessa forma, o NotebookLM respondeu de maneira ampla, priorizando uma
introdução resumida.

### Ajuste realizado

O prompt foi reformulado para solicitar:

- comparação por volume;
- uso de memória;
- modelo de execução;
- papel de cada ferramenta;
- exemplos práticos;
- apresentação em formato de tabela.

### Aprendizado

Perguntas abstratas tendem a produzir respostas abstratas.

Quanto mais específico for o objetivo do prompt, maior será a probabilidade de
a resposta apresentar critérios úteis para estudo e tomada de decisão.

---

## 3. A especificidade melhora a organização da resposta

### Problema observado

Ao solicitar apenas uma explicação sobre várias tecnologias, existe o risco de
o resultado se transformar em uma sequência de definições isoladas.

### Ajuste realizado

No segundo experimento, o prompt solicitou que Python, Pandas, PySpark, Docker e
Databricks fossem relacionados seguindo a evolução de um projeto local até uma
plataforma escalável.

Essa estrutura levou o NotebookLM a organizar a resposta nas seguintes etapas:

1. desenvolvimento local com Python e Pandas;
2. reprodução do ambiente com Docker;
3. processamento distribuído com PySpark;
4. execução e governança no Databricks.

### Resultado

A resposta apresentou uma narrativa mais clara e permitiu compreender como as
tecnologias podem participar de diferentes etapas de um fluxo de Engenharia de
Dados.

### Aprendizado

Solicitar uma sequência lógica ou um cenário de uso pode ser mais eficiente do
que pedir apenas definições individuais.

---

## 4. Respostas podem apresentar limites numéricos sem contexto

### Problema observado

Em uma das respostas, o NotebookLM apresentou valores específicos para indicar
quando Pandas ou PySpark deveriam ser utilizados, mencionando exemplos como:

- Pandas para conjuntos de dados de até aproximadamente 1 ou 2 GB;
- migração para PySpark ao ultrapassar aproximadamente 10 GB.

### Risco identificado

Esses valores podem ser interpretados como regras universais, embora a escolha
entre Pandas e PySpark também dependa de fatores como:

- memória disponível;
- formato dos arquivos;
- número e tipo das operações;
- nível de paralelismo;
- frequência do processamento;
- tempo aceitável de execução;
- infraestrutura disponível;
- custo de manutenção;
- crescimento esperado dos dados.

Um arquivo de determinado tamanho pode consumir muito mais memória depois de
ser carregado e transformado. Da mesma forma, um conjunto maior pode ainda ser
processado localmente dependendo da máquina e da estratégia utilizada.

### Tratamento adotado

Os valores mencionados pela IA serão tratados apenas como exemplos
aproximados, e não como limites técnicos rígidos.

### Aprendizado

Respostas que apresentam números muito específicos devem ser comparadas com as
fontes originais antes de serem incorporadas ao material final.

---

## 5. Simplificações técnicas podem esconder exceções

### Problema observado

A resposta descreveu o Pandas de maneira resumida como uma ferramenta
síncrona, executada em uma única máquina e limitada a uma única thread.

Essa descrição ajuda na comparação introdutória com o Spark, mas pode reduzir
um assunto mais complexo a uma regra absoluta.

### Risco identificado

Explicações simplificadas podem ser úteis didaticamente, mas também podem:

- ignorar otimizações internas;
- desconsiderar bibliotecas auxiliares;
- ocultar diferenças entre operações;
- transformar tendências gerais em regras universais;
- gerar interpretações incorretas sobre desempenho.

### Tratamento adotado

O miniguia deverá diferenciar:

- simplificações utilizadas para ensino;
- comportamento predominante da ferramenta;
- exceções técnicas;
- decisões que dependem do contexto.

### Aprendizado

Uma explicação clara não é necessariamente uma explicação completa.

---

## 6. A IA pode expandir o assunto além do solicitado

### Problema observado

Ao explicar a evolução até o Databricks, a resposta introduziu conceitos
adicionais, como:

- arquitetura medalhão;
- Unity Catalog;
- CI/CD;
- pipelines declarativos;
- automação de recursos;
- integração com Git.

Esses elementos podem ser relevantes, mas nem todos faziam parte diretamente
da pergunta inicial.

### Risco identificado

A inclusão de muitos conceitos pode:

- desviar o foco da questão principal;
- aumentar a complexidade para iniciantes;
- introduzir tecnologias ainda não presentes nas fontes prioritárias;
- dificultar a distinção entre conteúdo essencial e complementar.

### Tratamento adotado

Os conteúdos adicionais serão avaliados antes de entrar no miniguia.

Quando forem relevantes, serão apresentados como aprofundamento, e não como
parte obrigatória do fluxo básico.

### Aprendizado

Uma resposta mais extensa não é automaticamente uma resposta melhor.

O conteúdo deve ser avaliado de acordo com o objetivo original da pergunta.

---

## 7. A presença de citações não elimina a necessidade de validação

### Problema observado

O NotebookLM apresenta referências associadas às respostas, o que facilita a
identificação das fontes utilizadas.

Entretanto, uma citação pode sustentar apenas parte de uma afirmação ou estar
relacionada a uma explicação mais geral.

### Risco identificado

Aceitar automaticamente uma resposta por possuir citações pode levar à
incorporação de:

- interpretações excessivamente amplas;
- generalizações;
- valores fora de contexto;
- conclusões que não aparecem diretamente na fonte;
- combinações de ideias provenientes de documentos diferentes.

### Tratamento adotado

Afirmações importantes serão verificadas diretamente nas fontes oficiais,
principalmente quando envolverem:

- números;
- limitações técnicas;
- recomendações de arquitetura;
- comparações de desempenho;
- práticas de segurança;
- decisões de implantação.

### Aprendizado

A citação facilita a validação, mas não substitui a leitura crítica da fonte.

---

## 8. Muitas fontes podem reduzir o foco da resposta

### Problema observado

O notebook utilizado no projeto contém um número elevado de fontes sobre
Pandas, PySpark, Docker, Spark, Databricks e Engenharia de Dados.

Embora essa variedade aumente a quantidade de contexto disponível, ela também
pode levar a respostas que misturam tópicos diferentes.

### Possíveis consequências

- respostas excessivamente abrangentes;
- utilização de fontes pouco relacionadas à pergunta;
- repetição de conceitos;
- inclusão de ferramentas não solicitadas;
- dificuldade para identificar a origem de algumas afirmações.

### Estratégia adotada

Antes de cada pergunta, serão priorizadas apenas as fontes relacionadas ao
tema analisado.

Exemplos:

- Pandas e PySpark para comparações de escalabilidade;
- Docker e Docker Compose para ambientes reproduzíveis;
- Spark e Databricks para processamento distribuído;
- livro e arquitetura de referência para conceitos gerais.

### Aprendizado

A qualidade da seleção de fontes pode ser mais importante do que a quantidade
total disponível.

---

## 9. Fontes complementares podem conter simplificações

### Problema observado

Além das documentações oficiais, o projeto utiliza:

- artigos do Medium;
- blogs técnicos;
- vídeos;
- tutoriais;
- comparações produzidas por empresas.

Essas fontes geralmente são mais didáticas e práticas, mas podem apresentar:

- opiniões pessoais;
- simplificações;
- comandos desatualizados;
- configurações específicas de determinado ambiente;
- ausência de explicações sobre limitações;
- boas práticas tratadas como regras universais.

### Estratégia adotada

As fontes complementares serão utilizadas para:

- exemplos;
- analogias;
- laboratórios;
- explicações introdutórias;
- comparação entre abordagens.

As documentações oficiais serão priorizadas para validar:

- comportamento das ferramentas;
- configurações;
- APIs;
- arquitetura;
- limitações;
- recomendações técnicas.

### Aprendizado

Uma fonte pode ser didaticamente boa sem ser a melhor autoridade técnica sobre
o assunto.

---

## 10. Limitações na geração de exemplos práticos

### Problema observado

Quando solicitado a criar exemplos, o NotebookLM pode combinar conceitos
presentes em fontes diferentes e produzir um cenário aparentemente coerente.

Entretanto, o exemplo nem sempre representa uma implementação completa ou
diretamente executável.

### Possíveis problemas

- ausência de dependências;
- versões incompatíveis;
- comandos incompletos;
- configurações não explicadas;
- código ilustrativo tratado como código de produção;
- mistura entre conceitos de Docker e Spark;
- suposição de infraestrutura não mencionada.

### Estratégia adotada

Os exemplos gerados serão classificados como:

- conceituais;
- pseudocódigo;
- demonstrativos;
- executáveis.

Somente exemplos testados serão apresentados como executáveis.

### Aprendizado

Código plausível não significa código validado.

---

## 11. Limitações do escopo do projeto

Este projeto não pretende produzir uma documentação completa sobre todas as
tecnologias estudadas.

O escopo está concentrado em compreender:

- o papel do Pandas na análise e prototipagem local;
- a transição para processamento distribuído com PySpark;
- o uso do Docker para reprodução de ambientes;
- a relação entre Apache Spark, PySpark e Databricks;
- a evolução de um fluxo local para uma plataforma escalável.

Tópicos como segurança, otimização avançada, custos em cloud, observabilidade,
orquestração e governança poderão ser mencionados, mas não serão explorados em
profundidade.

---

## 12. Quadro-resumo das cicatrizes

| Cicatriz observada | Consequência | Estratégia utilizada |
|---|---|---|
| Prompt excessivamente amplo | Resposta superficial | Definir critérios e formato |
| Muitas fontes selecionadas | Perda de foco | Selecionar fontes por assunto |
| Limites numéricos rígidos | Generalização incorreta | Validar contexto e documentação |
| Explicações simplificadas | Perda de nuances | Registrar exceções e limitações |
| Conteúdo além do solicitado | Aumento desnecessário do escopo | Separar conteúdo principal e complementar |
| Citações aceitas sem revisão | Possível interpretação incorreta | Consultar diretamente a fonte |
| Exemplos não testados | Código aparentemente correto | Classificar e testar os exemplos |
| Blogs tratados como autoridade | Risco de conteúdo desatualizado | Priorizar documentação oficial |

---

## 13. Conclusão

Os experimentos demonstraram que o NotebookLM pode organizar conteúdos,
relacionar ferramentas e transformar fontes técnicas em explicações mais
acessíveis.

Entretanto, os resultados dependem diretamente de:

- qualidade das fontes;
- seleção dos documentos;
- especificidade do prompt;
- contexto fornecido;
- validação realizada pelo usuário.

A ferramenta funciona melhor como apoio ao processo de aprendizagem do que
como substituta da documentação oficial ou da análise crítica.

As principais cicatrizes observadas mostram que o uso responsável de
inteligência artificial exige formular boas perguntas, verificar afirmações e
reconhecer os limites das respostas produzidas.
