- <sub>[Estrutura Analítica do Projeto](#estrutura-analítica-do-projeto)</sub>
	- <sub>[Pesquisa Preliminar](#pesquisa-preliminar)</sub>
		- <sub>[Técnicas de Verificação de Conformidade entre Documentação e Código](#técnicas-de-verificação-de-conformidade-entre-documentação-e-código)</sub>
		- <sub>[Técnicas de Validação de Conformidade entre Documentação e Código](#técnicas-de-validação-de-conformidade-entre-documentação-e-código)</sub>
		- <sub>[Processos de Verificação e Validação de Conformidade entre Documentação e Código](#processos-de-verificação-e-validação-de-conformidade-entre-documentao-e-código)</sub>
	- <sub>[Análise AS-IS](#análise-as-is)</sub>
		- <sub>[Processos e Técnicas de Verificação nos Grupos de GPP/MDS](#processos-e-técnicas-de-verificação-nos-grupos-de-gppmds)</sub>
		- <sub>[Processos e Técnicas de Validação nas Disciplinas de GPP/MDS](#processos-e-técnicas-de-validação-nas-disciplinas-de-gppmds)</sub>
	- <sub>[Confecção TO-BE](#confeco-to-be)</sub>
		- <sub>[Lista de Técnicas à Adotar](#lista-de-tcnicas-adotar)</sub>
		- <sub>[Definição dos Papéis](#definio-dos-papis)</sub>
		- <sub>[Definição do Processo](#definio-do-processo)</sub>
	- <sub>[Definição de Ferramentas](#definio-de-ferramentas)</sub>
		- <sub>[Catálogo de Funcionalidades Nativas do GitHub](#catlogo-de-funcionalidades-nativas-do-github)</sub>
		- <sub>[Catálogo de Funcionalidades de Extensões do GitHub](#catlogo-de-funcionalidades-de-extenses-do-github)</sub>
		- <sub>[Lista de Ferramentas para Atividades do Processo](#lista-de-ferramentas-para-atividades-do-processo)</sub>
		- <sub>[Formalização do Processo com Ferramentas](#formalizao-do-processo-com-ferramentas)</sub>
	- <sub>[Aplicação do Processo TO-BE](#aplicao-do-processo-to-be)</sub>
		- <sub>[Edital de Grupos Voluntários](#edital-de-grupos-voluntrios)</sub>
		- <sub>[Métricas da Aplicação do GQM do Processo](#mtricas-da-aplicao-do-gqm-do-processo)</sub>
		- <sub>[Formalização dos Resultados](#formalizao-dos-resultados)</sub>
- <sub>[Processo de Desenvolvimento do Projeto](#processo-de-desenvolvimento-do-projeto)</sub>
	- <sub>[Papéis](#papis)</sub>
	- <sub>[Atividades](#atividades)</sub>
- <sub>[Roadmap](#roadmap)</sub>
	- <sub>[Marcos do Projeto](#marcos-do-projeto)</sub>
- <sub>[Project Backlog](#project-backlog)</sub>
	- <sub>[Épicos](#picos)</sub>
	- <sub>[Tarefas](#tarefas)</sub>

# Plano de Elaboração do Projeto

O presente documento descreve o planejamento do projeto **Doc&Code** de forma generalista ao longo de todo o ciclo de vida e com alto teor de detalhes para o estado atual do planejamento do projeto. Os estados do planejamento do projeto são definidos de acordo com a fase atual do projeto. A fase de elicitação não é contemplada neste documento.

O estado atual do planejamento é [Pesquisa Preliminar](#pesquisa-preliminar), datado em `14/04/2017`. O responsável pela manutenção deste documento é [Jonathan Moraes](https://github.com/arkye).

Este documento é dívido em quatro seções, são elas:
1. [Estrutura Analítica do Projeto](#estrutura-analítica-do-projeto): Define as fases e suas respectivas entregas do projeto;
1. [Processo de Desenvolvimento do Projeto](#processo-de-desenvolvimento-do-projeto): Define as principais atividades iterativas para o desenvolvimento do projeto;
1. [Roadmap](#roadmap): Define a linha do tempo planejado de entregas para a fase atual do projeto e as posteriores;
1. [Project Backlog](#project-backlog): Define os principais requisitos do projeto e as tarefas planejadas da fase atual do projeto;

## Estrutura Analítica do Projeto

A Estrutura Analítica do Projeto (EAP) é um artefato que subdivide entregas do projeto em componentes menores e melhor gerencíaveis. A construção e manutenção da EAP para o contexto do projeto **Doc&Code** segue de acordo com as diretrizes da quinta edição do [PMBoK](https://www.pmi.org/pmbok-guide-standards/foundational/pmbok). A [Figura 1](https://raw.githubusercontent.com/fga-verival/2017-1Grupo1/master/doccode/resources/doccode_eap.png) representa a EAP em seu primeiro nível, definido estes de fases. São eles:
1. [Pesquisa Preliminar](#pesquisa-preliminar): Tal fase tem por objetivo criar insumos teóricos e técnicos acerca de técnicas, estudos e processos que tangenciam a verificação e validação de conformidade entre documentação e código de _software_ para a posterior confecção do processo **Doc&Code**;
1. [Análise AS-IS](#análise-as--is): Tal fase tem por objetivo mapear os processos e técnicas de verificação de conformidade entre documentação e código de _software_ que são atualmente executados por grupos de alunos durante o desenvolvimento de projetos e do processo e técnicas de validação de conformidade entre documentação e código de _software_ que são atualmente adotados pela equipe docente nas disciplinas de Gestão de Portifólios e Projetos de _Software_ (GPP) e Métodos de Desenvolvimento de _Software_ (MDS) do curso de Engenharia de _Software_ (ESW) da Universidade de Brasília (UnB). Tal fase conclui a primeira entrega do projeto;
1. [Confecção TO-BE](#confecção-to--be): Tal fase tem por objetivo desenvolver processo **Doc&Code**, este que é parte do produto final do projeto;
1. [Definição de Ferramentas](#definição-de-ferramentas): Tal fase tem por objetivo definir quais ferramentas quais ferramentas irão ser integrados no processo **Doc&Code** parra a primeira aplicação do mesmo. Tal fase conclui a segunda entrega do projeto;
1. [Aplicação do Processo TO-BE](#aplicação-do-processo-to--be): Tal fase tem por objetivo executar o processo **Doc&Code** e sumarizar os resultados do mesmo. Tal sumarização concluí o produto do projeto. Tal fase conclui o projeto.

[![EAP do Projeto Doc&Code](https://raw.githubusercontent.com/fga-verival/2017-1Grupo1/master/doccode/resources/doccode_eap.png)](https://raw.githubusercontent.com/fga-verival/2017-1Grupo1/master/doccode/resources/doccode_eap.png)

	Figura 1: Estrutura Analítica do Projeto Doc&Code

### Pesquisa Preliminar

Fase contemplada para a primeira entrega do projeto. Tem por objetivo criar insumos teóricos e técnicos acerca de técnicas, estudos e processos que tangenciam a verificação e validação de conformidade entre documentação e código de _software_. A [Figura 2](https://raw.githubusercontent.com/fga-verival/2017-1Grupo1/master/doccode/resources/doccode_eap_1.png) descreve as principais entregas desta fase. São elas:
1. [Técnicas de Verificação de Conformidade entre Documentação e Código](#técnicas-de-verificação-de-conformidade-entre-documentação-e-código): Catálogo de artigos que contemplam o enunciado e faz parte do contexto do projeto;
1. [Técnicas de Validação de Conformidade entre Documentação e Código](#técnicas-de-validação-de-conformidade-entre-documentação-e-código): Catálogo de artigos que contemplam o enunciado e faz parte do contexto do projeto;
1. [Processos de Verificação e Validação de Conformidade entre Documentação e Código](#processos-de-verificação-e-validação-de-conformidade-entre-documentação-e-código): Catálogo de artigos e documentos de projetos e processos que contemplam o enunciado e fazem parte do contexto do projeto;

[![Entregas de Pesquisa Preliminar](https://raw.githubusercontent.com/fga-verival/2017-1Grupo1/master/doccode/resources/doccode_eap_1.png)](https://raw.githubusercontent.com/fga-verival/2017-1Grupo1/master/doccode/resources/doccode_eap_1.png)

	Figura 2: Entregas de Pesquisa Preliminar

#### Técnicas de Verificação de Conformidade entre Documentação e Código

Tal entrega tem por objetivo documentar técnicas de verificação de conformidade entre documentação e código encontradas na comunidade acadêmica internacional. Tal catálogo estará disponível na Wiki do projeto, na página [Cátalogo de Técnicas de Verificação](../Catálogo-de-Técnicas-de-Verificação). Tal pesquisa seguirá as diretrizes da [Metodologia do Trabalho Científico](http://www.feevale.br/Comum/midias/8807f05a-14d0-4d5b-b1ad-1538f3aef538/E-book%20Metodologia%20do%20Trabalho%20Cientifico.pdf) (Prodanov, Freitas, 2013). O responsável por gerenciar esta entrega é [Gabriel Araújo](https://github.com/Gabiras12).

#### Técnicas de Validação de Conformidade entre Documentação e Código

Tal entrega tem por objetivo documentar técnicas de validação de conformidade entre documentação e código encontradas na comunidade acadêmica internacional. Tal catálogo estará disponível na Wiki do projeto, na página [Catálogo de Técnicas de Validação](../Catálogo-de-Técnicas-de-Validação). Tal pesquisa seguirá as diretrizes da [Metodologia do Trabalho Científico](http://www.feevale.br/Comum/midias/8807f05a-14d0-4d5b-b1ad-1538f3aef538/E-book%20Metodologia%20do%20Trabalho%20Cientifico.pdf) (Prodanov, Freitas, 2013). O responsável por gerenciar esta entrega é [Gabriel Araújo](https://github.com/Gabiras12).

#### Processos de Verificação e Validação de Conformidade entre Documentação e Código

Tal entrega tem por objetivo documentar processos de verificação e validação de conformidade entre documentação e código encontradas na comunidade acadêmica internacional e no mercado de Tecnologia da Informação (TI). Tal catálogo estará disponível na Wiki do projeto, na página [Cátalogo de Processos Relacionados](../Catálogo-de-Processos-Relacionados). Tal pesquisa seguirá as diretrizes da [Metodologia do Trabalho Científico](http://www.feevale.br/Comum/midias/8807f05a-14d0-4d5b-b1ad-1538f3aef538/E-book%20Metodologia%20do%20Trabalho%20Cientifico.pdf) (Prodanov, Freitas, 2013). O responsável por gerenciar esta entrega é [Luís Resende](https://github.com/luisfrvilela).

### Análise AS-IS

Última fase contemplada para a primeira entrega do projeto. Tem por objetivo mapear em forma de diagrama de processo e relatos técnicos os processos e técnicas de verificação de conformidade entre documentação e código de _software_ que são atualmente executados por grupos de alunos e pela equipe de docentes nas disciplinas de GPP e MDS do curso de ESW da UnB. Tal mapeamento estará disponível na Wiki do projeto, na página [Mapeamento AS-IS](../Mapeamento-AS--IS). O processo e técnicas que serão utilizados para o mapeamento seguirá as diretrizes definidas pelo [BPM CBoK](http://www.abpmp.org/resource/resmgr/Docs/ABPMP_CBOK_Guide__Portuguese.pdf) para análise de processos. A [Figura 3](https://raw.githubusercontent.com/fga-verival/2017-1Grupo1/master/doccode/resources/doccode_eap_2.png) descreve as principais entregas desta fase. São elas:
1. [Processos e Técnicas de Verificação de Conformidade entre Documentação e Código](#processos-e-técnicas-de-verificação-de-conformidade-entre-documentação-e-código): Mapeamento dos diferentes processos e técnicas de verificação adotados pelos grupos de alunos;
1. [Processos e Técnicas de Validação de Conformidade entre Documentação e Código](#processos-e-técnicas-de-verificação-de-conformidade-entre-documentação-e-código): Mapeamento do processo e técnicas de validação adotados pela equipe de docentes;

[![Entregas de Análise AS-IS](https://raw.githubusercontent.com/fga-verival/2017-1Grupo1/master/doccode/resources/doccode_eap_2.png)](https://raw.githubusercontent.com/fga-verival/2017-1Grupo1/master/doccode/resources/doccode_eap_2.png)

	Figura 3: Entregas de Análise AS-IS

#### Processos e Técnicas de Verificação nos Grupos de GPP/MDS

Tal entrega tem por objetivo mapear os diferentes processos e técnicas de verificação adotados pelos grupos de alunos das disciplinas de GPP e MDS. O mapeamento será estabelecido por moda e os desvios de moda, onde as técnicas e atividades mais utilizadas terão maior ênfase no mapa. O responsável por geerenciar esta entrega é [Jonathan Rufino](https://github.com/JonathanRufino)

#### Processos e Técnicas de Validação nas Disciplinas de GPP/MDS

Tal entrega tem por objetivo mapear os diferentes processos e técnicas de validação adotados pela equipe de docentes das disciplinas de GPP e MDS. O responsável por geerenciar esta entrega é [Jonathan Rufino](https://github.com/JonathanRufino)

### Confecção TO-BE

`Será descrito após o término da fase de elicitação`

[![Entregas de Confecção TO-BE](https://raw.githubusercontent.com/fga-verival/2017-1Grupo1/master/doccode/resources/doccode_eap_3.png)](https://raw.githubusercontent.com/fga-verival/2017-1Grupo1/master/doccode/resources/doccode_eap_3.png)

	Figura 3: Entregas de Confecção TO-BE

#### Lista de Técnicas à Adotar

`Será descrito após o término da fase de elicitação`

#### Definição dos Papéis

`Será descrito após o término da fase de elicitação`

#### Definição do Processo

`Será descrito após o término da fase de elicitação`

### Definição de Ferramentas

`Será descrito após o término da fase de pesquisa preliminar`

[![Entregas de Definição de Ferramentas](https://raw.githubusercontent.com/fga-verival/2017-1Grupo1/master/doccode/resources/doccode_eap_4.png)](https://raw.githubusercontent.com/fga-verival/2017-1Grupo1/master/doccode/resources/doccode_eap_4.png)

	Figura 4: Entregas de Definição de Ferramentas

#### Catálogo de Funcionalidades Nativas do GitHub

`Será descrito após o término da fase de pesquisa preliminar`

#### Catálogo de Funcionalidades de Extensões do GitHub

`Será descrito após o término da fase de pesquisa preliminar`

#### Lista de Ferramentas para Atividades do Processo

`Será descrito após o término da fase de pesquisa preliminar`

#### Formalização do Processo com Ferramentas

`Será descrito após o término da fase de pesquisa preliminar`

### Aplicação do Processo TO-BE

`Será descrito após o término da fase de Análise AS-IS`

[![Entregas de Aplicação do Processo TO-BE](https://raw.githubusercontent.com/fga-verival/2017-1Grupo1/master/doccode/resources/doccode_eap_5.png)](https://raw.githubusercontent.com/fga-verival/2017-1Grupo1/master/doccode/resources/doccode_eap_5.png)

	Figura 5: Entregas de Aplicação do Processo TO-BE

#### Edital de Grupos Voluntários

`Será descrito após o término da fase de Análise AS-IS`

#### Métricas da Aplicação do GQM do Processo

`Será descrito após o término da fase de Análise AS-IS`

#### Formalização dos Resultados

`Será descrito após o término da fase de Análise AS-IS`

## Processo de Desenvolvimento do Projeto

### Papéis

### Atividades

## Roadmap

### Marcos do Projeto

## Project Backlog

### Épicos

### Tarefas
