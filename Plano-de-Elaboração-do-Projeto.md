- <sub>[Estrutura Analítica do Projeto](#estrutura-analítica-do-projeto)</sub>
	- <sub>[Pesquisa Preliminar](#pesquisa-preliminar)</sub>
		- <sub>[Técnicas de Verificação de Conformidade entre Documentação e Código](#técnicas-de-verificação-de-conformidade-entre-documentação-e-código)</sub>
		- <sub>[Técnicas de Validação de Conformidade entre Documentação e Código](#técnicas-de-validação-de-conformidade-entre-documentação-e-código)</sub>
		- <sub>[Processos de Verificação e Validação de Conformidade entre Documentação e Código](#processos-de-verifica%C3%A7%C3%A3o-e-valida%C3%A7%C3%A3o-de-conformidade-entre-documenta%C3%A7%C3%A3o-e-c%C3%B3digo)</sub>
	- <sub>[Análise AS-IS](#análise-as-is)</sub>
		- <sub>[Processos e Técnicas de Verificação nos Grupos de GPP/MDS](#processos-e-técnicas-de-verificação-nos-grupos-de-gppmds)</sub>
		- <sub>[Processos e Técnicas de Validação nas Disciplinas de GPP/MDS](#processos-e-técnicas-de-validação-nas-disciplinas-de-gppmds)</sub>
	- <sub>Confecção TO-BE</sub>
		- <sub>Lista de Técnicas à Adotar</sub>
		- <sub>Definição dos Papéis</sub>
		- <sub>Definição do Processo</sub>
	- <sub>Definição de Ferramentas</sub>
		- <sub>Catálogo de Funcionalidades Nativas do GitHub</sub>
		- <sub>Catálogo de Funcionalidades de Extensões do GitHub</sub>
		- <sub>Lista de Ferramentas para Atividades do Processo</sub>
		- <sub>Formalização do Processo com Ferramentas</sub>
	- <sub>Aplicação do Processo TO-BE</sub>
		- <sub>Edital de Grupos Voluntários</sub>
		- <sub>Métricas da Aplicação do GQM do Processo</sub>
		- <sub>Formalização dos Resultados</sub>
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
1. [Análise AS-IS](#análise-as-is): Tal fase tem por objetivo mapear os processos e técnicas de verificação de conformidade entre documentação e código de _software_ que são atualmente executados por grupos de alunos durante o desenvolvimento de projetos e do processo e técnicas de validação de conformidade entre documentação e código de _software_ que são atualmente adotados pela equipe docente nas disciplinas de Gestão de Portifólios e Projetos de _Software_ (GPP) e Métodos de Desenvolvimento de _Software_ (MDS) do curso de Engenharia de _Software_ (ESW) da Universidade de Brasília (UnB). Tal fase conclui a primeira entrega do projeto;
1. [Confecção TO-BE](#confecção-to-be): Tal fase tem por objetivo desenvolver processo **Doc&Code**, este que é parte do produto final do projeto;
1. [Definição de Ferramentas](#definição-de-ferramentas): Tal fase tem por objetivo definir quais ferramentas quais ferramentas irão ser integrados no processo **Doc&Code** parra a primeira aplicação do mesmo. Tal fase conclui a segunda entrega do projeto;
1. [Aplicação do Processo TO-BE](#aplicação-do-processo-to-be): Tal fase tem por objetivo executar o processo **Doc&Code** e sumarizar os resultados do mesmo. Tal sumarização concluí o produto do projeto. Tal fase conclui o projeto.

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

Tal entrega tem por objetivo documentar técnicas de verificação de conformidade entre documentação e código encontradas na comunidade acadêmica internacional. Tal catálogo estará disponível na Wiki do projeto, na página [Cátalogo de Técnicas de Verificação](Catálogo-de-Técnicas-de-Verificação). Tal pesquisa seguirá as diretrizes da [Metodologia do Trabalho Científico](http://www.feevale.br/Comum/midias/8807f05a-14d0-4d5b-b1ad-1538f3aef538/E-book%20Metodologia%20do%20Trabalho%20Cientifico.pdf) (Prodanov, Freitas, 2013). O responsável por gerenciar esta entrega é [Gabriel Araújo](https://github.com/Gabiras12).

#### Técnicas de Validação de Conformidade entre Documentação e Código

Tal entrega tem por objetivo documentar técnicas de validação de conformidade entre documentação e código encontradas na comunidade acadêmica internacional. Tal catálogo estará disponível na Wiki do projeto, na página [Catálogo de Técnicas de Validação](Catálogo-de-Técnicas-de-Validação). Tal pesquisa seguirá as diretrizes da [Metodologia do Trabalho Científico](http://www.feevale.br/Comum/midias/8807f05a-14d0-4d5b-b1ad-1538f3aef538/E-book%20Metodologia%20do%20Trabalho%20Cientifico.pdf) (Prodanov, Freitas, 2013). O responsável por gerenciar esta entrega é [Gabriel Araújo](https://github.com/Gabiras12).

#### Processos de Verificação e Validação de Conformidade entre Documentação e Código

Tal entrega tem por objetivo documentar processos de verificação e validação de conformidade entre documentação e código encontradas na comunidade acadêmica internacional e no mercado de Tecnologia da Informação (TI). Tal catálogo estará disponível na Wiki do projeto, na página [Cátalogo de Processos Relacionados](Catálogo-de-Processos-Relacionados). Tal pesquisa seguirá as diretrizes da [Metodologia do Trabalho Científico](http://www.feevale.br/Comum/midias/8807f05a-14d0-4d5b-b1ad-1538f3aef538/E-book%20Metodologia%20do%20Trabalho%20Cientifico.pdf) (Prodanov, Freitas, 2013). O responsável por gerenciar esta entrega é [Luís Resende](https://github.com/luisfrvilela).

### Análise AS-IS

Última fase contemplada para a primeira entrega do projeto. Tem por objetivo mapear em forma de diagrama de processo e relatos técnicos os processos e técnicas de verificação de conformidade entre documentação e código de _software_ que são atualmente executados por grupos de alunos e pela equipe de docentes nas disciplinas de GPP e MDS do curso de ESW da UnB. Tal mapeamento estará disponível na Wiki do projeto, na página [Mapeamento AS-IS](Mapeamento-AS--IS). O processo e técnicas que serão utilizados para o mapeamento seguirá as diretrizes definidas pelo [BPM CBoK](http://www.abpmp.org/resource/resmgr/Docs/ABPMP_CBOK_Guide__Portuguese.pdf) para análise de processos. A [Figura 3](https://raw.githubusercontent.com/fga-verival/2017-1Grupo1/master/doccode/resources/doccode_eap_2.png) descreve as principais entregas desta fase. São elas:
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

O processo de desenvolvimento do projeto é feito de acordo com as diretrizes do [Scrum](https://www.scrum.org/resources/what-is-scrum), com pequenas adaptações para melhor execução no contexto deste projeto. As atividades foram concebidas de forma a garantir, também, conformidade com o modelo [Plan-Do-Check-Act](http://asq.org/learn-about-quality/project-planning-tools/overview/pdca-cycle.html) (PDCA) de melhoria de contínua de processo/desenvolvimento.

[![Processo de Desenvolvimento do Projeto](https://raw.githubusercontent.com/fga-verival/2017-1Grupo1/master/doccode/resources/VeV_Processo.png)](https://raw.githubusercontent.com/fga-verival/2017-1Grupo1/master/doccode/resources/VeV_Processo.png)

	Figura 6: Processo de Desenvolvimento do Projeto

### Papéis

* **Integrante**: Responsável pelo planejamento, execução e melhoria do processo de desenvolvimento. Responsável pelo desenvolvimento e manutenção dos artefatos produzidos, incluindo requisitos e produtos.
* **Líder**: Responsável pela organização das reuniões. Responsável pelo controle do planejamento do projeto. Responsável pelo gerenciamento do desenvolvimento do projeto. Responsável pela coleta de métricas da equipe do projeto.

### Atividades

1. **Planejamento da _Sprint_**: Definido pelo Scrum como uma reunião de planejamento do ciclo fixo de desenvolvimento do projeto (_sprint_), e é o equivalente ao _plan_ do PDCA. Tem por objetivo priorizar os requisitos do projeto de forma a gerar o menor produto viável que satisfaça o planejamento e que permita o avanço linear da equipe no _roadmap_.
	* Os principais artefatos de entrada são:
		* [Project Backlog](https://github.com/fga-verival/2017-1Grupo1/issues): Conjunto de requisitos, definidos por tarefas e seus conjuntos que definem marcos (épicos), do projeto. Tal organização é feita inspirada no [SAFe](http://www.scaledagileframework.com/);
		* Resumo da Retrospectiva da _Sprint_ Passada: _feedbacks_ fornecidos pela equipe no término da _sprint_ anterior.
	* O principal artefato de saída é:
		* [Sprint Backlog](https://github.com/fga-verival/2017-1Grupo1/issues#boards): Conjunto de tarefas priorizadas durante o planejamento da _sprint_.
1. **Execução da _Sprint_**: Realização das tarefas definidas durante o planejamento da _sprint_ durante o período fixado, e é o equivalente ao _do_ do PDCA. Tem por objetivo realizar a evolução incremental do projeto de forma sistemática e linear.
	* O principal artefato de entrada é:
		* [Sprint Backlog](https://github.com/fga-verival/2017-1Grupo1/issues#boards): Conjunto de tarefas priorizadas durante o planejamento da _sprint_.
	* A saída consiste em um conjunto de atualizações de artefatos no [repositório do projeto](https://github.com/fga-verival/2017-1Grupo1) e na [Wiki do projeto](https://github.com/fga-verival/2017-1Grupo1/wiki), de forma que tais artefatos definam ou auxiliem na definição do processo **Doc&Code**.
1. **Gerenciamento da _Sprint_**: Monitoramento da atividade de de execução da _Sprint_. Tem por objetivo coletar informações e métricas que auxiliem na melhoria contínua do processo do desenvolvimento do projeto.
	* Os principais artefatos de entrada são:
		* [Sprint Backlog](https://github.com/fga-verival/2017-1Grupo1/issues#boards): Conjunto de tarefas priorizadas durante o planejamento da _sprint_;
		* [Project Burndown](https://github.com/fga-verival/2017-1Grupo1/wiki#reports?report=burndown): Gráfico que estabelece o quanto do planejado foi realizado e o quanto resta realizar (no contexto do projeto como um todo);
		* _Feedbacks_ do estado de desenvolvimento das tarefas: Através do canal principal de comunicação, os integrantes informam o estado atual das tarefas. Tais informações auxiliam o líder a tomar decisões de mitigação de riscos durante a _sprint_;
		* Atualizações dos checklists das tarefas: Através das tarefas contidas no _backlog_ da _sprint_, os integrantes sinalizam quais sub-tarefas já foram realizadas. Tais atualizações auxiliam o líder a tomar decisões de mitigação de riscos durante a _sprint_;
	* Os principais artefatos de saída são:
		* [Project Burndown](https://github.com/fga-verival/2017-1Grupo1/wiki#reports?report=burndown): Gráfico que estabelece o quanto do planejado foi realizado e o quanto resta realizar (no contexto do projeto como um todo);
		* [Sprint Backlog](https://github.com/fga-verival/2017-1Grupo1/issues#boards): Conjunto de tarefas priorizadas durante o planejamento da _sprint_;
1. **Revisão da _Sprint_**: Definido pelo Scrum como reunião de validação do desenvolvimento realizado durante a _sprint_, e é o equivalente ao _check_ do PDCA. Tem por objetivo mensurar qualitativamente os insumos/artefatos desenvolvidos. Professores e monitores poderão participar como validadores durante a revisão da _sprint_.
	* A entrada consiste em um conjunto de atualizações de artefatos no [repositório do projeto](https://github.com/fga-verival/2017-1Grupo1) e na [Wiki do projeto](https://github.com/fga-verival/2017-1Grupo1/wiki);
	* A saída consiste em _feedbacks_ dos envolvidos acerca dos artefatos e das tarefas.
1. **Retrospectiva da _Sprint_**: Definido pelo Scrum como reunião de verificação e validação do processo de desenvolvimento e do próprio desenvolvimento realizado durante a _sprint_, e é o equivalente ao _act_ do PDCA. Tem por objetivo definir potenciais de mudanças e melhorias no processo de desenvolvimento, e na atualização do _project backlog_.
	* Os principais artefatos de entrada são:
		* [Sprint Backlog](https://github.com/fga-verival/2017-1Grupo1/issues#boards): Conjunto de tarefas priorizadas durante o planejamento da _sprint_;
		* [Project Backlog](https://github.com/fga-verival/2017-1Grupo1/issues): Conjunto de requisitos, definidos por tarefas e seus conjuntos que definem marcos (épicos), do projeto. Tal organização é feita inspirada no [SAFe](http://www.scaledagileframework.com/);
		* [Project Burndown](https://github.com/fga-verival/2017-1Grupo1/wiki#reports?report=burndown): Gráfico que estabelece o quanto do planejado foi realizado e o quanto resta realizar (no contexto do projeto como um todo);
		* _Feedbacks_ apresentados durante a execução e gerenciado pelo líder;
		* _Feedbacks_ apresentados durante a revisão da _sprint_.
	* Os principais artefatos de saída são:
		* [Project Backlog](https://github.com/fga-verival/2017-1Grupo1/issues): Conjunto de requisitos, definidos por tarefas e seus conjuntos que definem marcos (épicos), do projeto. Tal organização é feita inspirada no [SAFe](http://www.scaledagileframework.com/);
		* Resumo da Retrospectiva: _feedbacks_ fornecidos pela equipe durante a retrospectiva da _sprint_.

## Roadmap

`Será descrito após o término da fase de elicitação`

### Marcos do Projeto

`Será descrito após o término da fase de elicitação`

## Project Backlog

`Será descrito após o término da fase de elicitação`

### Épicos

`Será descrito após o término da fase de elicitação`

### Tarefas

`Será descrito após o término da fase de elicitação`
