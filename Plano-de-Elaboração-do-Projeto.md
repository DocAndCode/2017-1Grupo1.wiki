## Sumário

<sub>[1. Estrutura Analítica do Projeto](#1-estrutura-anal%C3%ADtica-do-projeto)</sub><br>
<sub>[2. Processo de Desenvolvimento do Projeto](#2-processo-de-desenvolvimento-do-projeto)</sub><br>
<sub>[3. Roadmap](#3-roadmap)</sub><br>
<sub>[4. Project Backlog](#4-project-backlog)</sub><br>

----

## Siglas

| Siglas | Significado |
|--------|-------------|
| ESW | Engenharia de _Software_ |
| GPP | Gestão de Portifólios e Projetos de _Software_ |
| MDS | Métodos de Desenvolvimento de _Software_ |
| PDCA | _Plan-Do-Check-Act_ |
| TI | Tecnologia da Informação |
| UnB | Universidade de Brasília |

# Plano de Elaboração do Projeto

O presente documento descreve o planejamento do projeto **Doc&Code** de forma generalista ao longo de todo o ciclo de vida e com alto teor de detalhes para o estado atual do planejamento do projeto. Os estados do planejamento do projeto são definidos de acordo com a fase atual do projeto. A fase de elicitação não é contemplada neste documento.

O estado atual do planejamento é [Confecção TO-BE](#13-confec%C3%A7%C3%A3o-to-be), datado em `22/04/2017`. O responsável pela manutenção deste documento é [Jonathan Moraes](https://github.com/arkye).

Este documento é divido em quatro seções, são elas:
1. [Estrutura Analítica do Projeto](#1-estrutura-anal%C3%ADtica-do-projeto): Define as fases e suas respectivas entregas do projeto;
1. [Processo de Desenvolvimento do Projeto](#2-processo-de-desenvolvimento-do-projeto): Define as principais atividades iterativas para o desenvolvimento do projeto;
1. [Roadmap](#3-roadmap): Define a linha do tempo planejado de entregas para a fase atual do projeto e as posteriores;
1. [Project Backlog](#4-project-backlog): Define os principais requisitos do projeto e as tarefas planejadas da fase atual do projeto.

## 1. Estrutura Analítica do Projeto

A Estrutura Analítica do Projeto (EAP) é um artefato que subdivide entregas do projeto em componentes menores e melhor gerencíaveis. A construção e manutenção da EAP para o contexto do projeto **Doc&Code** segue de acordo com as diretrizes da quinta edição do [PMBoK](https://www.pmi.org/pmbok-guide-standards/foundational/pmbok). A [Figura 1](https://github.com/fga-verival/2017-1Grupo1/wiki/imagens/doccode_eap.png) representa a EAP em seu primeiro nível, definido estes de fases. São elas:
1. [Pesquisa Preliminar](#11-pesquisa-preliminar): Tal fase tem por objetivo criar insumos teóricos e técnicos acerca de técnicas, estudos e processos que tangenciam a verificação e validação de conformidade entre documentação e código de _software_ para a posterior confecção do processo **Doc&Code**;
1. [Análise AS-IS](#12-an%C3%A1lise-as-is): Tal fase tem por objetivo mapear os processos e técnicas de verificação de conformidade entre documentação e código de _software_ que são atualmente executados por grupos de alunos durante o desenvolvimento de projetos e do processo e técnicas de validação de conformidade entre documentação e código de _software_ que são atualmente adotados pela equipe docente nas disciplinas de Gestão de Portifólios e Projetos de _Software_ (GPP) e Métodos de Desenvolvimento de _Software_ (MDS) do curso de Engenharia de _Software_ (ESW) da Universidade de Brasília (UnB). Tal fase conclui a primeira entrega do projeto;
1. [Confecção TO-BE](#13-confec%C3%A7%C3%A3o-to-be): Tal fase tem por objetivo desenvolver o processo **Doc&Code**, este que é parte do produto final do projeto;
1. [Definição de Ferramentas](#14-defini%C3%A7%C3%A3o-de-ferramentas): Tal fase tem por objetivo definir quais ferramentas irão ser integrados no processo **Doc&Code** para a primeira aplicação do mesmo. Tal fase conclui a segunda entrega do projeto;
1. [Aplicação do Processo TO-BE](#15-aplica%C3%A7%C3%A3o-do-processo-to-be): Tal fase tem por objetivo executar o processo **Doc&Code** e sumarizar os resultados do mesmo. Tal sumarização concluí o produto do projeto. Tal fase conclui o projeto.

[![EAP do Projeto Doc&Code](https://github.com/fga-verival/2017-1Grupo1/wiki/imagens/doccode_eap.png)](https://github.com/fga-verival/2017-1Grupo1/wiki/imagens/doccode_eap.png)

	Figura 1: Estrutura Analítica do Projeto Doc&Code

### 1.1. Pesquisa Preliminar

Fase contemplada para a primeira entrega do projeto. Tem por objetivo criar insumos teóricos e técnicos acerca de técnicas, estudos e processos que tangenciam a verificação e validação de conformidade entre documentação e código de _software_. A [Figura 2](https://github.com/fga-verival/2017-1Grupo1/wiki/imagens/doccode_eap_1.png) descreve as principais entregas desta fase. São elas:
1. [Técnicas de Verificação de Conformidade entre Documentação e Código](#111-t%C3%A9cnicas-de-verifica%C3%A7%C3%A3o-de-conformidade-entre-documenta%C3%A7%C3%A3o-e-c%C3%B3digo): Catálogo de artigos que contemplam o enunciado e faz parte do contexto do projeto;
1. [Técnicas de Validação de Conformidade entre Documentação e Código](#112-t%C3%A9cnicas-de-valida%C3%A7%C3%A3o-de-conformidade-entre-documenta%C3%A7%C3%A3o-e-c%C3%B3digo): Catálogo de artigos que contemplam o enunciado e faz parte do contexto do projeto;
1. [Processos de Verificação e Validação de Conformidade entre Documentação e Código](#113-processos-de-verifica%C3%A7%C3%A3o-e-valida%C3%A7%C3%A3o-de-conformidade-entre-documenta%C3%A7%C3%A3o-e-c%C3%B3digo): Catálogo de artigos e documentos de projetos e processos que contemplam o enunciado e fazem parte do contexto do projeto.

[![Entregas de Pesquisa Preliminar](https://github.com/fga-verival/2017-1Grupo1/wiki/imagens/doccode_eap_1.png)](https://github.com/fga-verival/2017-1Grupo1/wiki/imagens/doccode_eap_1.png)

	Figura 2: Entregas de Pesquisa Preliminar

#### 1.1.1. Técnicas de Verificação de Conformidade entre Documentação e Código

Tal entrega tem por objetivo documentar técnicas de verificação de conformidade entre documentação e código encontradas na comunidade acadêmica internacional. Tal catálogo estará disponível na Wiki do projeto, na página [Cátalogo de Técnicas de Verificação](Catálogo-de-Técnicas-de-Verificação). Tal pesquisa seguirá as diretrizes da [Metodologia do Trabalho Científico](http://www.feevale.br/Comum/midias/8807f05a-14d0-4d5b-b1ad-1538f3aef538/E-book%20Metodologia%20do%20Trabalho%20Cientifico.pdf) (Prodanov, Freitas, 2013). O responsável por gerenciar esta entrega é [Gabriel Araújo](https://github.com/Gabiras12).

#### 1.1.2. Técnicas de Validação de Conformidade entre Documentação e Código

Tal entrega tem por objetivo documentar técnicas de validação de conformidade entre documentação e código encontradas na comunidade acadêmica internacional. Tal catálogo estará disponível na Wiki do projeto, na página [Catálogo de Técnicas de Validação](Catálogo-de-Técnicas-de-Validação). Tal pesquisa seguirá as diretrizes da [Metodologia do Trabalho Científico](http://www.feevale.br/Comum/midias/8807f05a-14d0-4d5b-b1ad-1538f3aef538/E-book%20Metodologia%20do%20Trabalho%20Cientifico.pdf) (Prodanov, Freitas, 2013). O responsável por gerenciar esta entrega é [Gabriel Araújo](https://github.com/Gabiras12).

#### 1.1.3. Processos de Verificação e Validação de Conformidade entre Documentação e Código

Tal entrega tem por objetivo documentar processos de verificação e validação de conformidade entre documentação e código encontradas na comunidade acadêmica internacional e no mercado de Tecnologia da Informação (TI). Tal catálogo estará disponível na Wiki do projeto, na página [Cátalogo de Processos Relacionados](Catálogo-de-Processos-Relacionados). Tal pesquisa seguirá as diretrizes da [Metodologia do Trabalho Científico](http://www.feevale.br/Comum/midias/8807f05a-14d0-4d5b-b1ad-1538f3aef538/E-book%20Metodologia%20do%20Trabalho%20Cientifico.pdf) (Prodanov, Freitas, 2013). O responsável por gerenciar esta entrega é [Luís Resende](https://github.com/luisfrvilela).

### 1.2. Análise AS-IS

Última fase contemplada para a primeira entrega do projeto. Tem por objetivo mapear em forma de diagrama de processo e relatos técnicos os processos e técnicas de verificação de conformidade entre documentação e código de _software_ que são atualmente executados por grupos de alunos e pela equipe de docentes nas disciplinas de GPP e MDS do curso de ESW da UnB. Tal mapeamento estará disponível na Wiki do projeto, na página [Mapeamento AS-IS](Mapeamento-AS---IS). O processo e técnicas que serão utilizados para o mapeamento seguirá as diretrizes definidas pelo [BPM CBoK](http://www.abpmp.org/resource/resmgr/Docs/ABPMP_CBOK_Guide__Portuguese.pdf) para análise de processos. A [Figura 3](https://github.com/fga-verival/2017-1Grupo1/wiki/imagens/doccode_eap_2.png) descreve as principais entregas desta fase. São elas:
1. [Processos e Técnicas de Verificação de Conformidade entre Documentação e Código](#121-processos-e-t%C3%A9cnicas-de-verifica%C3%A7%C3%A3o-nos-grupos-de-gppmds): Mapeamento dos diferentes processos e técnicas de verificação adotados pelos grupos de alunos;
1. [Processos e Técnicas de Validação de Conformidade entre Documentação e Código](#122-processos-e-t%C3%A9cnicas-de-valida%C3%A7%C3%A3o-nas-disciplinas-de-gppmds): Mapeamento do processo e técnicas de validação adotados pela equipe de docentes.

[![Entregas de Análise AS-IS](https://github.com/fga-verival/2017-1Grupo1/wiki/imagens/doccode_eap_2.png)](https://github.com/fga-verival/2017-1Grupo1/wiki/imagens/doccode_eap_2.png)

	Figura 3: Entregas de Análise AS-IS

#### 1.2.1. Processos e Técnicas de Verificação nos Grupos de GPP/MDS

Tal entrega tem por objetivo mapear os diferentes processos e técnicas de verificação adotados pelos grupos de alunos das disciplinas de GPP e MDS. O mapeamento será estabelecido por moda e os desvios de moda, onde as técnicas e atividades mais utilizadas terão maior ênfase no mapa. O responsável por gerenciar esta entrega é [Jonathan Rufino](https://github.com/JonathanRufino).

#### 1.2.2. Processos e Técnicas de Validação nas Disciplinas de GPP/MDS

Tal entrega tem por objetivo mapear os diferentes processos e técnicas de validação adotados pela equipe de docentes das disciplinas de GPP e MDS. O responsável por gerenciar esta entrega é [Jonathan Rufino](https://github.com/JonathanRufino)

### 1.3. Confecção TO-BE

Primeira fase contemplada para a segunda entrega do projeto. Tem por objetivo desenvolver um melhor processo para verificação e validação de conformidade entre documentação e código de _software_ para grupos de alunos e docentes das disciplinas de GPP e MDS do curso de ESW da UnB. Tal processo estará disponível na Wiki do projeto, na página [Processo TO-BE](Processo-TO-BE). A [Figura 4](https://github.com/fga-verival/2017-1Grupo1/wiki/imagens/doccode_eap_3.png) descreve as principais entregas desta fase. São elas:
1. [Lista de Técnicas à Adotar](#131-lista-de-t%C3%A9cnicas-%C3%A0-adotar): Formalização das técnicas à serem adotadas no processo TO-BE;
1. [Definição dos Papéis](#132-defini%C3%A7%C3%A3o-dos-pap%C3%A9is): Formalização dos papéis à serem desempenhados no processo TO-BE;
1. [Definição do Processo](#133-defini%C3%A7%C3%A3o-do-processo): Desenvolvimento do processo TO-BE, contemplando as técnicas e papéis formalizadas anteriormente.

[![Entregas de Confecção TO-BE](https://github.com/fga-verival/2017-1Grupo1/wiki/imagens/doccode_eap_3.png)](https://github.com/fga-verival/2017-1Grupo1/wiki/imagens/doccode_eap_3.png)

	Figura 4: Entregas de Confecção TO-BE

#### 1.3.1. Lista de Técnicas à Adotar

Tal entrega tem por objetivo selecionar as técnicas identificadas na fase de [Análise AS-IS](#12-an%C3%A1lise-as-is) que melhores se adequam ao contexto do processo TO-BE, de forma que, ao executar tal técnica, possa melhorar a conformidade entre documentação e código. O responsável por gerenciar esta entrega é [Tâmara Barbosa](https://github.com/tamarabarbosa).

#### 1.3.2. Definição dos Papéis

Tal entrega tem por objetivo identificar e catalogar os principais papéis e suas devidas responsabilidades para serem aplicados no processo TO-BE. O responsável por gerenciar esta entrega é [Laércio Júnior](https://github.com/laercios).

#### 1.3.3. Definição do Processo

Tal entrega tem por objetivo desenvolver o processo TO-BE, sumarizando todos os estudos e pesquisas para um processo completo, robusto e eficiente. É a principal entrega do projeto. O responsável por gerenciar esta entrega é [Phelipe Wener](https://github.com/pwener)

### 1.4. Definição de Ferramentas

Segunda e última fase contemplada para a segunda entrega do projeto. Tem por objetivo inserir ferramentas que permitam uma melhor execução do processo TO-BE para o contexto das disciplinas de GPP e MDS do curso de ESW da UnB. Tais ferramentas escolhidas estarão definidas na Wiki do projeto, na página [Ferramentas do Processo](Ferramentas-do-Processo). A [Figura 5](https://github.com/fga-verival/2017-1Grupo1/wiki/imagens/doccode_eap_4.png) descreve as principais entregas desta fase. São elas:
1. [Catálogo de Funcionalidades Nativas do Github](#141-cat%C3%A1logo-de-funcionalidades-nativas-do-github): Mapeamento das diferentes ferramentas disponíveis nativamente na plataforma Github que podem ser integradas ao processo TO-BE;
1. [Catálogo de Funcionalidades de Extensões do Github](#142-cat%C3%A1logo-de-funcionalidades-de-extens%C3%B5es-do-github): Mapeamento das diferentes ferramentas disponíveis como extensões na plataforma Github que podem ser integradas ao processo TO-BE;
1. [Lista de Ferramentas para Atividades do Processo](#143-lista-de-ferramentas-para-atividades-do-processo): Seleção das ferramentas mapeadas para inserção no processo TO-BE;
1. [Formalização do Processo com Ferramentas](#144-formaliza%C3%A7%C3%A3o-do-processo-com-ferramentas): Formalização através de manuais anexados às diferentes atividades do processo TO-BE.

[![Entregas de Definição de Ferramentas](https://github.com/fga-verival/2017-1Grupo1/wiki/imagens/doccode_eap_4.png)](https://github.com/fga-verival/2017-1Grupo1/wiki/imagens/doccode_eap_4.png)

	Figura 4: Entregas de Definição de Ferramentas

#### 1.4.1 Catálogo de Funcionalidades Nativas do GitHub

Tal entrega tem por objetvo mapear as diferentes ferramentas disponíveis nativamente na platforma Github que podem ser integradas ao proceso TO-BE. Tal mapeamento deve estar de acordo com um [GQM](https://en.wikipedia.org/wiki/GQM) a ser definido para análise e catalogação das ferramentas. Tal catálogo estará disponível na Wiki do projeto, na página [Catálogo de Ferramentas](Catálogo-de-Ferramentas). O responsável por gerenciar esta entrega é [Pedro Sales](https://github.com/PedroHenriqueSales).

#### 1.4.2. Catálogo de Funcionalidades de Extensões do GitHub

Tal entrega tem por objetivo mapear as diferentes ferramentas disponíveis como extensões na plataforma Github que podem ser integradas ao processo TO-BE. Tal mapeamento deve estar de acordo com um [GQM](https://en.wikipedia.org/wiki/GQM) a ser definido para análise e catalogação das ferramentas. Tal catálogo estará disponível na Wiki do projeto, na página [Catálogo de Ferramentas](Catálogo-de-Ferramentas). O responsável por gerenciar esta entrega é [Rafael Rabetti](https://github.com/rafaelrabetti).

#### 1.4.3. Lista de Ferramentas para Atividades do Processo

Tal entrega tem por objetivo selecionar as ferramentas para inserção no processo TO-BE, de acordo com o mapeamento realizado nas entregas anteriores. Tal seleção deve ser realizada de acordo com os resultados do GQM desenvolvido. Tal seleção estará disponível na Wiki do projeto, na página [Seleção das Ferramentas](Seleção-das-Ferramentas). O responsável por gerenciar esta entrega é [Luís Resende](https://github.com/luisfrvilela).

#### 1.4.4. Formalização do Processo com Ferramentas

Tal entrega tem por objetivo desenvolver os manuais de utilização das ferramentas para serem anexadas ao processo TO-BE, de forma a otimizar a realização da mesma. Caso alguma ferramenta exija alterações no processo TO-BE, deve ser gerado uma versão secundária do mesmo, contemplando tais mudanças. Tais manuais estarão disponíveis nas definições das atividades do processo TO-BE. O responsável por gerenciar esta entrega é [Jonathan Moraes](https://github.com/arkye).

### 1.5. Aplicação do Processo TO-BE

`Será descrito após o término da segunda entrega do projeto.`

[![Entregas de Aplicação do Processo TO-BE](https://github.com/fga-verival/2017-1Grupo1/wiki/imagens/doccode_eap_5.png)](https://github.com/fga-verival/2017-1Grupo1/wiki/imagens/doccode_eap_5.png)

	Figura 5: Entregas de Aplicação do Processo TO-BE

#### 1.5.1. Edital de Grupos Voluntários

`Será descrito após o término da segunda entrega do projeto.`

#### 1.5.2. Métricas da Aplicação do GQM do Processo

`Será descrito após o término da segunda entrega do projeto.`

#### 1.5.3. Formalização dos Resultados

`Será descrito após o término da segunda entrega do projeto.`

## 2. Processo de Desenvolvimento do Projeto

O processo de desenvolvimento do projeto é feito de acordo com as diretrizes do [Scrum](https://www.scrum.org/resources/what-is-scrum), com pequenas adaptações para melhor execução no contexto deste projeto. As atividades foram concebidas de forma a garantir, também, conformidade com o modelo [Plan-Do-Check-Act](http://asq.org/learn-about-quality/project-planning-tools/overview/pdca-cycle.html) (PDCA) de melhoria contínua de processo/desenvolvimento. O responsável pela manutenção e gerenciamento deste processo é [Jonathan Moraes](https://github.com/arkye). A [Figura 6](https://github.com/fga-verival/2017-1Grupo1/wiki/imagens/VeV_Processo.png) descreve em forma de diagrama o processo de desenvolvimento do projeto.

[![Processo de Desenvolvimento do Projeto](https://github.com/fga-verival/2017-1Grupo1/wiki/imagens/VeV_Processo.png)](https://github.com/fga-verival/2017-1Grupo1/wiki/imagens/VeV_Processo.png)

	Figura 6: Processo de Desenvolvimento do Projeto

### 2.1. Papéis

Dois papéis foram definidos pelo docente da disciplina, e são contemplados no processo conforme descritos à seguir:

#### 2.1.1. Integrante

* Responsável pelo planejamento, execução e melhoria do processo de desenvolvimento;
* Responsável pelo desenvolvimento e manutenção dos artefatos produzidos, incluindo requisitos e produtos.

#### 2.1.2. Líder

* Responsável pela organização das reuniões;
* Responsável pelo controle do planejamento do projeto;
* Responsável pelo gerenciamento do desenvolvimento do projeto;
* Responsável pela coleta de métricas da equipe do projeto.

### 2.2. Atividades

Cinco atividades compõem o processo de desenvolvimento do projeto. São elas:

#### 2.2.1. Planejamento da Sprint

Definido pelo Scrum como uma reunião de planejamento do ciclo fixo de desenvolvimento do projeto (_sprint_), e é o equivalente ao _plan_ do PDCA. Tem por objetivo priorizar os requisitos do projeto de forma a gerar o menor produto viável que satisfaça o planejamento e que permita o avanço linear da equipe no _roadmap_.
* Os principais artefatos de entrada são:
	* [Project Backlog](https://github.com/fga-verival/2017-1Grupo1/issues): Conjunto de requisitos, definidos por tarefas e seus conjuntos que definem marcos (épicos), do projeto. Tal organização é feita inspirada no [SAFe](http://www.scaledagileframework.com/);
	* Resumo da Retrospectiva da _Sprint_ Passada: _feedbacks_ fornecidos pela equipe no término da _sprint_ anterior.
* O principal artefato de saída é:
	* [Sprint Backlog](https://github.com/fga-verival/2017-1Grupo1/issues#boards): Conjunto de tarefas priorizadas durante o planejamento da _sprint_.

#### 2.2.2. Execução da Sprint

Realização das tarefas definidas durante o planejamento da _sprint_ durante o período fixado, e é o equivalente ao _do_ do PDCA. Tem por objetivo realizar a evolução incremental do projeto de forma sistemática e linear.
* O principal artefato de entrada é:
	* [Sprint Backlog](https://github.com/fga-verival/2017-1Grupo1/issues#boards): Conjunto de tarefas priorizadas durante o planejamento da _sprint_.
* A saída consiste em um conjunto de atualizações de artefatos no [repositório do projeto](https://github.com/fga-verival/2017-1Grupo1) e na [Wiki do projeto](https://github.com/fga-verival/2017-1Grupo1/wiki), de forma que tais artefatos definam ou auxiliem na definição do processo **Doc&Code**.

#### 2.2.3. Gerenciamento da Sprint

Monitoramento da atividade de de execução da _Sprint_. Tem por objetivo coletar informações e métricas que auxiliem na melhoria contínua do processo do desenvolvimento do projeto.
* Os principais artefatos de entrada são:
	* [Sprint Backlog](https://github.com/fga-verival/2017-1Grupo1/issues#boards): Conjunto de tarefas priorizadas durante o planejamento da _sprint_;
	* [Project Burndown](https://github.com/fga-verival/2017-1Grupo1/wiki#reports?report=burndown): Gráfico que estabelece o quanto do planejado foi realizado e o quanto resta realizar (no contexto do projeto como um todo);
	* _Feedbacks_ do estado de desenvolvimento das tarefas: Através do canal principal de comunicação, os integrantes informam o estado atual das tarefas. Tais informações auxiliam o líder a tomar decisões de mitigação de riscos durante a _sprint_;
	* Atualizações dos checklists das tarefas: Através das tarefas contidas no _backlog_ da _sprint_, os integrantes sinalizam quais sub-tarefas já foram realizadas. Tais atualizações auxiliam o líder a tomar decisões de mitigação de riscos durante a _sprint_.
* Os principais artefatos de saída são:
	* [Project Burndown](https://github.com/fga-verival/2017-1Grupo1/wiki#reports?report=burndown): Gráfico que estabelece o quanto do planejado foi realizado e o quanto resta realizar (no contexto do projeto como um todo);
	* [Sprint Backlog](https://github.com/fga-verival/2017-1Grupo1/issues#boards): Conjunto de tarefas priorizadas durante o planejamento da _sprint_.

#### 2.2.4. Revisão da Sprint

Definido pelo Scrum como reunião de validação do desenvolvimento realizado durante a _sprint_, e é o equivalente ao _check_ do PDCA. Tem por objetivo mensurar qualitativamente os insumos/artefatos desenvolvidos. Professores e monitores poderão participar como validadores durante a revisão da _sprint_.
* A entrada consiste em um conjunto de atualizações de artefatos no [repositório do projeto](https://github.com/fga-verival/2017-1Grupo1) e na [Wiki do projeto](https://github.com/fga-verival/2017-1Grupo1/wiki);
* A saída consiste em _feedbacks_ dos envolvidos acerca dos artefatos e das tarefas.

#### 2.2.5. Retrospectiva da Sprint

Definido pelo Scrum como reunião de verificação e validação do processo de desenvolvimento e do próprio desenvolvimento realizado durante a _sprint_, e é o equivalente ao _act_ do PDCA. Tem por objetivo definir potenciais de mudanças e melhorias no processo de desenvolvimento, e na atualização do _project backlog_.
* Os principais artefatos de entrada são:
	* [Sprint Backlog](https://github.com/fga-verival/2017-1Grupo1/issues#boards): Conjunto de tarefas priorizadas durante o planejamento da _sprint_;
	* [Project Backlog](https://github.com/fga-verival/2017-1Grupo1/issues): Conjunto de requisitos, definidos por tarefas e seus conjuntos que definem marcos (épicos), do projeto. Tal organização é feita inspirada no [SAFe](http://www.scaledagileframework.com/);
	* [Project Burndown](https://github.com/fga-verival/2017-1Grupo1/wiki#reports?report=burndown): Gráfico que estabelece o quanto do planejado foi realizado e o quanto resta realizar (no contexto do projeto como um todo);
	* _Feedbacks_ apresentados durante a execução e gerenciado pelo líder;
	* _Feedbacks_ apresentados durante a revisão da _sprint_.
* Os principais artefatos de saída são:
	* [Project Backlog](https://github.com/fga-verival/2017-1Grupo1/issues): Conjunto de requisitos, definidos por tarefas e seus conjuntos que definem marcos (épicos), do projeto. Tal organização é feita inspirada no [SAFe](http://www.scaledagileframework.com/);
	* Resumo da Retrospectiva: _feedbacks_ fornecidos pela equipe durante a retrospectiva da _sprint_.

## 3. Roadmap

O _roadmap_ do projeto é um artefato de gerenciamento que descreve em forma de diagrama de linha-do-tempo os principais marcos do projeto, com as respectivas datas e versões do produto final. Tal desenvolvimento e manutenção deste artefato seguem as diretrizes definidas no [SAFe](http://www.scaledagileframework.com/roadmap/) acerca de _roadmap_. O responsável pelo desenvolvimento e manutenção deste artefato é [Jonathan Moraes](https://github.com/arkye). A [Figura 7](https://github.com/fga-verival/2017-1Grupo1/wiki/imagens/VeV_Processo.png) descreve em forma de diagrama o _roadmap_ do projeto.

[![Roadmap do Projeto](https://github.com/fga-verival/2017-1Grupo1/wiki/imagens/doccode_roadmap.png)](https://github.com/fga-verival/2017-1Grupo1/wiki/imagens/doccode_roadmap.png)

	Figura 7: Roadmap do Projeto

### 3.1. Marcos do Projeto

Atualmente, há quatro marcos definidos para o projeto e são descritos à seguir.

#### 3.1.1. Primeira Entrega do Projeto

* **Data de Realização**: 24 de Abril de 2017
* **Tipo de Marco**: Apresentação
* **Responsável**: [Jonathan Moraes](https://github.com/arkye)
* **Principais Metas**:
	1. Elicitação definida;
	1. Processos de verificação e validação pesquisados e catalogados;
	1. Técnicas de verificação e validação pesquisadas e catalogadas;
	1. Formalização AS-IS de GPP/MDS.

#### 3.1.2. Confecção TO-BE

* **Data-Limite**: 16 de Maio de 2017
* **Tipo de Marco**: Desenvolvimento
* **Versão do Produto**: 1.0
* **Responsável**: [Jonathan Moraes](https://github.com/arkye)
* **Principais Metas**:
	1. Formalização das técnicas;
	1. Definição dos papéis;
	1. Definição da versão 1.0 do **Doc&Code**.

#### 3.1.3. Definição de Ferramentas

* **Data-Limite**: 08 de Junho de 2017
* **Tipo de Marco**: Desenvolvimento
* **Versão do Produto**: 1.1
* **Responsável**: [Jonathan Moraes](https://github.com/arkye)
* **Principais Metas**:
	1. Catálogo de ferramentas;
	1. Definição das ferramentas;
	1. Definição da versão 1.1 do **Doc&Code**.

#### 3.1.4. Segunda Entrega do Projeto

* **Data de Realização**: 12 de Junho de 2017
* **Tipo de Marco**: Apresentação
* **Responsável**: [Jonathan Moraes](https://github.com/arkye)
* **Principais Metas**: `À definir após atualização do plano de ensino`

## 4. Project Backlog

O _Project Backlog_ é o catálogo de requisitos do projeto, conforme descrito no [Scrum](https://www.scrum.org/resources/what-is-scrum). Para cada _sprint_, tais requisitos são priorizados e extraídos para o _Sprint Backlog_, mantidos na seção de [issues](https://github.com/fga-verival/2017-1Grupo1/issues) do repositório do projeto. O responsável pelo gerenciamento dos requisitos do projeto é [Jonathan Moraes](https://github.com/arkye). Requisitos podem ser divididos em duas categorias, são eles:
* [Épicos](#41-%C3%89picos): Conjunto de tarefas que somados proporcionam entrega de grande valor para o projeto;
* [Tarefas](#42-tarefas): Requisitos que ao serem desenvolvidos acrescentam valor à um épico definido.

### 4.1. Épicos

#### E1: Pesquisa Preliminar

`Tal épico foi plenamente desenvolvido.`

#### E2: Análise AS-IS

`Tal épico foi plenamente desenvolvido.`

#### E3: Doc&Code 1.0

* **Valor do Épico**: Altíssimo
* **Tarefas**: [E3T06](#e3t06---selecionar-t%C3%A9cnicas), [E3T07](#e3t07---definir-pap%C3%A9is), [E3T08](#e3t08---definir-processo)
* **Pontuação**: 23 pontos
* **Sprints Destinadas ao Épico**:
	* **Sprint 3**: 24/04/2017 ~ 03/05/2017 (8 dias úteis)
	* **Sprint 4**: 05/05/2017 ~ 16/05/2017 (8 dias úteis)
* **Burndown**: `Após o ínicio da Sprint 3`

#### E4: Doc&Code 1.1

* **Valor do Épico**: Alto
* **Tarefas**: [E4T09](#e4t09---catalogar-funcionalidades-nativas), [E4T10](#e4t10---catalogar-funcionalidades-de-extens%C3%B5es), [E4T11](#e4t11---selecionar-ferramentas), [E4T12](#e4t12---definir-atualiza%C3%A7%C3%A3o-do-processo)
* **Pontuação**: 17 pontos
* **Sprints Destinadas ao Épico**:
	* **Sprint 5**: 17/05/2017 ~ 26/05/2017 (8 dias úteis)
	* **Sprint 6**: 29/05/2017 ~ 07/06/2017 (8 dias úteis)
* **Burndown**: `Após o ínicio da Sprint 5`

### 4.2. Tarefas

#### E1T01 - Pesquisar e Catalogar Técnicas de Verificação

`Tal tarefa foi plenamente desenvolvida`

#### E1T02 - Pesquisar e Catalogar Técnicas de Validação

`Tal tarefa foi plenamente desenvolvida`

#### E1T03 - Pesquisar e Catalogar Processos de Verificação e Validação

`Tal tarefa foi plenamente desenvolvida`

#### E2T04 - Mapear Grupos de GPP/MDS

`Tal tarefa foi plenamente desenvolvida`

#### E2T05 - Mapear Docentes de GPP/MDS

`Tal tarefa foi plenamente desenvolvida`

#### E3T06 - Selecionar Técnicas

* **Valor da Tarefa**: Médio
* **Responsável**: [Tâmara Barbosa](https://github.com/tamarabarbosa)
* **Pontuação**: 5 pontos
* **Sprint Planejada**: (3) 24/04/2017 ~ 03/05/2017 (8 dias úteis)
* **Burndown**: `Após o ínicio da Sprint 3`

#### E3T07 - Definir Papéis

* **Valor da Tarefa**: Médio
* **Responsável**: [Laércio Júnior](https://github.com/laercios)
* **Pontuação**: 5 pontos
* **Sprint Planejada**: (3) 24/04/2017 ~ 03/05/2017 (8 dias úteis)
* **Burndown**: `Após o ínicio da Sprint 3`

#### E3T08 - Definir Processo

* **Valor da Tarefa**: Altíssimo
* **Responsável**: [Phelipe Wener](https://github.com/pwener)
* **Pontuação**: 13 pontos
* **Sprint Planejada**: (4) 05/05/2017 ~ 16/05/2017 (8 dias úteis)
* **Burndown**: `Após o ínicio da Sprint 4`

#### E4T09 - Catalogar Funcionalidades Nativas

* **Valor da Tarefa**: Médio
* **Responsável**: [Pedro Sales](https://github.com/PedroHenriqueSales)
* **Pontuação**: 3 pontos
* **Sprint Planejada**: (5) 17/05/2017 ~ 26/05/2017 (8 dias úteis)
* **Burndown**: `Após o ínicio da Sprint 5`

#### E4T10 - Catalogar Funcionalidades de Extensões

* **Valor da Tarefa**: Médio
* **Responsável**: [Rafael Rabetti](https://github.com/rafaelrabetti)
* **Pontuação**: 3 pontos
* **Sprint Planejada**: (5) 17/05/2017 ~ 26/05/2017 (8 dias úteis)
* **Burndown**: `Após o ínicio da Sprint 5`

#### E4T11 - Selecionar Ferramentas

* **Valor da Tarefa**: Médio
* **Responsável**: [Luís Resende](https://github.com/luisfrvilela)
* **Pontuação**: 3 pontos
* **Sprint Planejada**: (5) 17/05/2017 ~ 26/05/2017 (8 dias úteis)
* **Burndown**: `Após o ínicio da Sprint 5`

#### E4T12 - Definir Atualização do Processo

* **Valor da Tarefa**: Altíssimo
* **Responsável**: [Jonathan Moraes](https://github.com/arkye)
* **Pontuação**: 8 pontos
* **Sprint Planejada**: (6) 29/05/2017 ~ 07/06/2017 (8 dias úteis)
* **Burndown**: `Após o ínicio da Sprint 6`
