## Sumário

<sub>[1. Processo: Planejar](#1-processo-planejar)</sub><br>
<sub>[2. Processo: Preparar](#2-processo-preparar)</sub><br>
<sub>[3. Processo: Manter Requisitos](#3-processo-manter-requisitos)</sub><br>
<sub>[4. Processo: Manter Código-Fonte](#4-processo-manter-c%C3%B3digo-fonte)</sub><br>
<sub>[5. Processo: Rastrear](#5-processo-rastrear)</sub><br>
<sub>[6. Processo: Apresentar](#6-processo-apresentar)</sub><br>
<sub>[7. Papéis](#7-pap%C3%A9is)</sub><br>
<sub>[8. Artefatos](#8-artefatos)</sub><br>

## Siglas

| Siglas | Significado |
|--------|-------------|
| ER | Engenharia de Requisitos |
| ESW | Engenharia de _Software_ |
| GPP | Gestão de Projetos |
| GPP | Gestão de Portifólios e Projetos de _Software_ |
| MDS | Métodos de Desenvolvimento de _Software_ |
| RUP | _Rational Unified Process_ |
| UnB | Universidade de Brasília |
| V&V | Verificação & Validação de _Software_ |
| XP | _eXtreme Programming_ |


# Processo - Doc&Code

O processo **Doc&Code** é uma solução de rastreabilidade entre requisitos e código-fonte para o contexto das disciplinas de GPP & MDS do curso de ESW da UnB. O presente processo é resultado de estudos e pesquisas acerca de V&V, ER, e GP durante a disciplina de V&V do curso de ESW da UnB, primeiro semestre de 2017.

Dentre as características do processo **Doc&Code**, destaca-se:

* **Conformidade** aos contextos preditivos, adaptativos e híbridos;
* **Facilidade** de execução e manutenção;
* **Eficiência** no que tange à rastreabilidade de requisitos e código-fonte.

A [Figura 1](imagens/doccode_macro.png) descreve o macro-processo Doc&Code, contemplado pelos seguintes processos:

1. [Planejar](#1-processo-planejar): Processo inicial do projeto/fase/iteração. Objetiva estabelecer os planos e diretrizes para a execução do processo **Doc&Code**;
1. [Preparar](#2-processo-preparar): Objetiva organizar o projeto/fase/iteração para a execução do processo **Doc&Code**;
1. [Manter Requisitos](#3-processo-manter-requisitos): Objetiva gerenciar a evolução dos requisitos no contexto do processo **Doc&Code**;
1. [Manter Código-Fonte](#4-processo-manter-código-fonte): Objetiva gerenciar a evolução do código-fonte no contexto do processo **Doc&Code**;
1. [Rastrear](#5-processo-rastrear): Objetiva gerar a rastreabilidade entre requisitos e código-fonte no contexto do processo **Doc&Code**;
1. [Artefatos](#6-processo-apresentar): Objetiva direcionar a apresentação da evolução do projeto no contexto do processo **Doc&Code**.

![Macro-Processo Doc&Code](imagens/doccode_macro.png)

> **Figura 1**: Macro-Processo Doc&Code.

## 1. Processo: Planejar

O processo planejar pode ser integrado à fase de elaboração do RUP, à atividade metodológica de planejamento do XP, ou em qualquer contexto que antecede o desenvolvimento de _software_ em um projeto. A [Figura 2](imagens/doccode_planejar.png) descreve o processo Planejar, contemplado pelas seguintes atividades:

1. [Definir Gerência de Qualidade](#11-atividade-definir-ger%C3%AAncia-de-qualidade): O [gerente de qualidade](#71-gerente-de-qualidade) estabelece diretrizes/processos/etapas de modo a garantir a qualidade do projeto em relação à requisitos e código-fonte;
1. [Aprovar Gerência de Qualidade](#12-atividade-aprovar-ger%C3%AAncia-de-qualidade): A [equipe](#72-equipe) realiza ajustes das diretrizes/processos/etapas para adequar aos interesses da [equipe](#72-equipe) e aprova os mesmos;
1. [Definir Metas de Qualidade do Projeto](#13-atividade-definir-metas-de-qualidade-do-projeto): A [equipe](#72-equipe) estabelece metas de qualidade do projeto em relação à requisitos e código-fonte. Tais metas servirão como limites mínimos para cada fase/iteração e/ou como requisitos essenciais para a entrega do produto final;
1. [Definir Metas de Qualidade da Iteração](#14-atividade-definir-metas-de-qualidade-da-itera%C3%A7%C3%A3o): A [equipe](#72-equipe) estabelece metas de qualidade específicas da fase/iteração do projeto. Tais metas servirão como requisitos essenciais de validação da evolução do produto durante a fase/iteração atual;
1. [Definir Responsabilidades](#15-atividade-definir-responsabilidades): A [equipe](#72-equipe) estabelece vínculo ao papel do Gerente de Qualidade à um ou mais integrantes, de modo a garantir a execução e manutenção do processo **Doc&Code** durante a fase/iteração atual;
1. [Manter Planejamento](#16-atividade-manter-planejamento): O planejamento realizado é documentado e mantido de acordo com o processo corrente do projeto pelo [gerente de qualidade](#71-gerente-de-qualidade).

![Processo: Planejar](imagens/doccode_planejar.png)

> **Figura 2**: Processo: Planejar.

### 1.1 Atividade: Definir Gerência de Qualidade

* **Descrição**: Definir Gerência de Qualidade envolve estabelecer diretrizes, processos e/ou etapas de modo que a realização dos mesmos assertem os requisitos de qualidade ao longo da evolução do projeto e produto. Desta forma, esta atividade permite definir como serão levantados e mantidos as características de qualidade do projeto e produto.
* **_Checklist_**:
	1. Como será levantado as características de qualidade do projeto?
	1. Como será mantido as características de qualidade do projeto?
	1. Como será levantado as características de qualidade do produto?
	1. Como será mantido as características de qualidade do produto?
	1. Quais são os requisitos de qualidade entre documentação e código?
	1. Qual é a gestão estratégica para cumprir os requisitos e características do projeto?
	1. Qual é a gestão estratégica para cumprir os requisitos e características do produto?
* **Responsável**: [Gerente de Qualidade](#71-gerente-de-qualidade)
* **Pré-Condições**: Projeto foi iniciado **E** é o primeiro planejamento do projeto
* **Artefatos de Entrada**: Insumos de outros processos do projeto corrente
* **Artefatos de Saída**: [Guia de Gerência de Qualidade](#81-guia-de-ger%C3%AAncia-de-qualidade)
* **Pós-Condições**: Iniciar atividade [Aprovar Gerência de Qualidade](#12-atividade-aprovar-ger%C3%AAncia-de-qualidade)
* **Referências**: [Projeto Modelo - Guia de Gerência de Qualidade](#PM)

### 1.2 Atividade: Aprovar Gerência de Qualidade

* **Descrição**: A apresentação do Guia de Gerência de Qualidade e sua aprovação é uma atividade que deve ser realizada por todos os integrantes do projeto, de forma que o que foi definido e o que deve ser feito estão presentes no conhecimento coletivo da equipe. Desta forma, esta atividade permite compartilhar e fomentar a apropriação do processo à equipe.
* **_Checklist_**:
	1. O guia foi compreendido por todos?
	1. O guia foi adaptado de forma a garantir o aceite da equipe?
	1. O guia está acessível e compartilhável?
* **Responsável**: [Equipe](#72-equipe)
* **Pré-Condições**: Foi definida a gerência de qualidade do projeto
* **Artefatos de Entrada**: [Guia de Gerência de Qualidade](#81-guia-de-ger%C3%AAncia-de-qualidade)
* **Artefatos de Saída**: [Guia de Gerência de Qualidade](#81-guia-de-ger%C3%AAncia-de-qualidade)
* **Pós-Condições**: Iniciar atividade [Definir Metas de Qualidade do Projeto](#13-atividade-definir-metas-de-qualidade-do-projeto)
* **Referências**: [Projeto Modelo - Evolução do Guia de Gerência de Qualidade](#PM)

### 1.3 Atividade: Definir Metas de Qualidade do Projeto

* **Descrição**: Sob posse do guia, são definidas as metas de qualidade do projeto. Em particular, são definidas as metas de conformidade entre requisitos e código-fonte que devem ser garantidas ao longo de todo o projeto.
* **_Checklist_**:
	1. Quais são as metas de qualidade do projeto?
	1. Quais são as metas de conformidade entre requisitos e código-fonte do projeto?
	1. As metas estão acessíveis e compartilháveis?
* **Responsável**: [Equipe](#72-equipe)
* **Pré-Condições**: Foi aprovada a gerência de qualidade do projeto
* **Artefatos de Entrada**: [Guia de Gerência de Qualidade](#81-guia-de-ger%C3%AAncia-de-qualidade)
* **Artefatos de Saída**: [Metas de Qualidade do Projeto](#82-metas-do-projeto)
* **Pós-Condições**: Iniciar atividade [Definir Metas de Qualidade da Iteração](#14-atividade-definir-metas-de-qualidade-da-itera%C3%A7%C3%A3o)
* **Referências**: [Projeto Modelo - Metas](#PM)

### 1.4 Atividade: Definir Metas de Qualidade da Iteração

* **Descrição**: Sob posse do guia e das metas de qualidade do projeto, são definidas as metas de qualidade da fase/iteração. Em particular, são definidas as metas de conformidade entre requisitos e código-fonte que devem ser garantidas ao longo da fase/iteração.
* **_Checklist_**:
	1. Quais são as metas de qualidade da iteração?
	1. Quais são as metas de conformidade entre requisitos e código-fonte da iteração?
	1. As metas estão acessíveis e compartilháveis?
* **Responsável**: [Equipe](#72-equipe)
* **Pré-Condições**: Foram aprovadas as metas de qualidade do projeto **OU** Houve início do projeto e não é o primeiro planejamento do projeto
* **Artefatos de Entrada**: [Guia de Gerência de Qualidade](#81-guia-de-ger%C3%AAncia-de-qualidade), [Metas de Qualidade do Projeto](#82-metas-do-projeto)
* **Artefatos de Saída**: [Metas de Qualidade da Iteração](#83-metas-da-itera%C3%A7%C3%A3o)
* **Pós-Condições**: Iniciar atividade [Definir Responsabilidades](#15-atividade-definir-responsabilidades)
* **Referências**: [Projeto Modelo - Metas](#PM)

### 1.5 Atividade: Definir Responsabilidades

* **Descrição**: Uma vez definidas as metas, deve-se definir os responsáveis pela gerência de qualidade do projeto de modo que o desenvolvimento do projeto satisfaça tais metas.
* **_Checklist_**:
	1. Quem é ou quem são os responsáveis pela gerência de qualidade durante a fase/iteração atual?
	1. As responsabilidades estão acessíveis e compartilháveis?
* **Responsável**: [Equipe](#72-equipe)
* **Pré-Condições**: Foram aprovadas as metas de qualidade da iteração
* **Artefatos de Entrada**: [Guia de Gerência de Qualidade](#81-guia-de-ger%C3%AAncia-de-qualidade), [Metas de Qualidade do Projeto](#82-metas-do-projeto), [Metas de Qualidade da Iteração](#83-metas-da-itera%C3%A7%C3%A3o)
* **Artefatos de Saída**: [Quadro de Responsabilidades](#84-quadro-de-responsabilidades)
* **Pós-Condições**: Iniciar atividade [Manter Planejamento](#16-atividade-manter-planejamento)
* **Referências**: [Projeto Modelo - Quadro de Responsabilidades](#PM)

### 1.6 Atividade: Manter Planejamento

* **Descrição**: Artefatos são atualizados de acordo com a evolução do projeto;
* **_Checklist_**:
	1. Os artefatos evoluíram de acordo com o projeto?
	1. Os artefatos estão devidamente atualizados?
	1. Os artefatos estão acessíveis e compartilháveis?
* **Responsável**: [Equipe](#72-equipe)
* **Pré-Condições**: Foram aprovadas as responsabilidades da fase/iteração atual
* **Artefatos de Entrada**: [Guia de Gerência de Qualidade](#81-guia-de-ger%C3%AAncia-de-qualidade), [Metas de Qualidade do Projeto](#82-metas-do-projeto), [Metas de Qualidade da Iteração](#83-metas-da-itera%C3%A7%C3%A3o), [Quadro de Responsabilidades](#84-quadro-de-responsabilidades), insumos de outros processos do projeto corrente
* **Artefatos de Saída**: [Guia de Gerência de Qualidade](#81-guia-de-ger%C3%AAncia-de-qualidade), [Metas de Qualidade do Projeto](#82-metas-do-projeto), [Metas de Qualidade da Iteração](#83-metas-da-itera%C3%A7%C3%A3o), [Quadro de Responsabilidades](QR), insumos de outros processos do projeto corrente
* **Pós-Condições**: Finalizar processo de planejamento
* **Referências**: [Projeto Modelo - Planejar](#PM)

## 2. Processo: Preparar

O processo preparar pode ser integrado à fase de elaboração do RUP, à atividade metodológica de planejamento do XP, ou em qualquer contexto que antecede o desenvolvimento de _software_ em um projeto. A [Figura 3](imagens/doccode_preparar.png) descreve o processo Preparar, contemplado pelas seguintes atividades:

1. [Definir Ambiente do Projeto](#): O [gerente de qualidade](#71-gerente-de-qualidade) define os itens de configuração do projeto na _baseline_ atual;
1. [Aprovar Ambiente do Projeto](#): A [equipe](#72-equipe) realiza ajustes dos itens de configuração para adequar aos interesses da [equipe](#72-equipe) e aprova os mesmos;
1. [Preparar Dojô Doc&Code](#): O [gerente de qualidade](#71-gerente-de-qualidade) prepara e marca o Dojô para ensinar a execução do processo **Doc&Code** à equipe;
1. [Realizar Dojô Doc&Code](#): A [equipe](#72-equipe) realiza o Dojô para aprender a execução do processo **Doc&code**;
1. [Manter Ambiente do Projeto](#): A preparação realizada é documentada e mantida de acordo com o processo corrente do projeto pelo [gerente de qualidade](#71-gerente-de-qualidade).

![Processo: Preparar](imagens/doccode_preparar.png)

> **Figura 3**: Processo: Preparar

### 2.1 Atividade: Definir Ambiente do Projeto

### 2.2 Atividade: Aprovar Ambiente do Projeto

### 2.3 Atividade: Preparar Dojô Doc&Code

### 2.4 Atividade: Realizar Dojô Doc&Code

### 2.5 Atividade: Manter Ambiente do Projeto

## 3. Processo: Manter Requisitos

### 3.1 Atividade: Gerenciar Mudanças de Requisitos

### 3.2 Atividade: Atualizar Estados dos Requisitos

## 4. Processo: Manter Código-Fonte

### 4.1 Atividade: Gerenciar Mudanças de Código-Fonte

### 4.2 Atividade: _Commitar_ com Referências aos Requisitos

## 5. Processo: Rastrear

### 5.1 Atividade: Preparar Requisitos

### 5.2 Atividade: Preparar Código-Fonte

### 5.3 Atividade: Utilizar Ferramenta de Rastreio

### 5.4 Atividade: Atualizar Documentos

## 6. Processo: Apresentar

### 6.1 Atividade: Organizar Apresentação

### 6.2 Atividade: Preparar Apresentação

### 6.3 Atividade: Apresentar Evolução do Projeto

### 6.4 Atividade: Sumarizar _Feedbacks_

## 7. Papéis

### 7.1 Gerente de Qualidade

### 7.2 Equipe

## 8. Artefatos

### 8.1 Guia de Gerência de Qualidade

### 8.2 Metas do Projeto

### 8.3 Metas da Iteração

### 8.4 Quadro de Responsabilidades

### 8.5 Itens de Configuração

### 8.6 Guia Dojô de Doc&Code

### 8.7 Requisitos

### 8.8 Código-Fonte

### 8.9 Evolução de Requisitos

### 8.10 Apresentação

### 8.11 _Feedbacks_
