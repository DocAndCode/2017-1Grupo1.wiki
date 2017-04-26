## Sumário

<sub>[1. Objetivo Geral](#1-objetivo-geral)</sub><br>
<sub>[2. Objetivos Específicos](#2-objetivos-especificos)</sub><br>
<sub>[3. Proposta de Solução](#3-proposta-de-solução)</sub><br>

----

## Siglas

| Siglas | Significado |
|--------|-------------|
| GPP | Gestão de Portifólios e Projetos de _Software_ |
| MDS | Métodos de Desenvolvimento de _Software_ |

# 1. Objetivo Geral

As disciplinas de GPP e MDS, são integradas no campus com o intuito de entregar ao final de cada período letivo, softwares feitos em grupos de em média dez pessoas, dentre o qual estão gerentes e desenvolvedores. Tendo em vista algumas inconsistências entre documentação e código percebida no decorrer dos semestres nos projetos desenvolvidos nas disciplinas de GPP e MDS, o presente projeto tem como objetivo geral **definir um processo bem definido de verificação e validação entre os artefatos documentais e de código produzidos**, de forma a garantir para estes uma maior conformidade de um para com outro, bem como uma apresentação condizente dos projetos desenvolvidos.

# 1.1. Justificativa

Sanando as causas do [problema](https://github.com/fga-verival/2017-1Grupo1/wiki/Problema) identificado, busca-se garantir rastreabilidade segura em todo o corpo do projeto, bem como maior previsibilidade de problemas e estratégias de correção, além de padronização e coerência no que se refere ao projeto em si.

Aplicando-se o processo na dinâmica da disciplina, tem-se por objetivo ainda que o mesmo processo de verificação e validação possa garantir aos alunos uma melhor absorção e aprendizagem do conteúdo lecionado, bem como a dinamicidade dos processos que compreendem as disciplinas, tornando a experiência de execução a mais próxima e adequada possível ao mercado real.

# 2. Objetivos Específicos

## 2.1. Padronizar Documentação

### 2.1.1. Como é feito atualmente e qual é o efeito?

Cada equipe produz um documento com uma certa estrutura e sequência de informações, sendo bastante diversificada. Documentos pouco padronizados dificultam a construção, as pessoas ficam perdidas na hora de cria-los, sendo na avaliação dos documentos ainda mais dificultada.

### 2.1.2. Como poderia ser resolvido?

A padronização de documentação pode trazer benefícios significantes para a resolução de empecilhos na produção do projeto bem como na avaliação. Seria necessário que as equipes seguissem um "template" no qual fossem avaliados, dessa forma o "template" é um fator importante de orientação para as pessoas que estão cursando a disciplina e para as pessoas nas quais estão avaliando, ajudaria na localização de informações específicas bem como na agilidade de avaliação da documentação.

### 2.1.3. Como seria implementado ?

A padronização dos documentos pode se tornar parte do processo de criação dos documentos bem como da avaliação. Sendo o tempo e esforço desprendidos para criação e avaliação do processo proposto visto que uma das causas do problema é a falta de tempo. A falta de conhecimento dos alunos também será afetada, visto que um processo bem definido irá ajudar na construção do conhecimento seja ela para criar novos documentos ou avaliar os documentos já produzidos.

### 2.1.4. Como saber se a solução proposta funcionou, quais métricas poderiam ser coletadas ?

Métricas como tempo de avaliação e produção dos documentos também podem ser medidas, para fins de coleta de resultado. Quanto menor for o tempo da proposta nova em relação com a atual, melhor é o resultado.

## 2.2 Padronizar Código

### 2.2.1. Como é feito atualmente e qual é o efeieto ?

Cada equipe faz o código de uma certa forma, com certos padrões nos quais outras equipes não necessáriamente seguem,  os códigos das diciplinas não seguem um padrão único.

### 2.2.2. Como poderia ser resolvido?

Existe uma necessidade na padronização dos códigos, a utilização de um único padrão. A padronização teria como base princípios nos quais ajudariam na rastreabilidade, associação a outros documentos, verificação e validação do trabalho. A facilidade na avaliação dos trabalhos iria trazer uma maior agilidade e individualidade na entrega de "feedback", fazendo com que os trabalhos tenham uma maior qualidade em um tempo de produção e avaliação menores. O processo de padronização do código deverá ser universal e funcionar com várias liguagens de programação e várias arquiteturas, visto a diversidade entre as soluções que deverão ser apresentadas pelas equipes. A padronização deve associar documentos de alto nível com os de baixo nível, como por exemplo associar partes do código com a conclusão de uma história de usuário(ou caso de uso). Definições do cliente, exigencias e regras de negócio também devem ser associadas ao código, facilitando assim a rastreabilidade e a fácil transição entre as camadas de abstração durante a avaliação e desenvolvimento. As associações podem ser feitas por meio de tag definidas, tag que irão realizar a ligação entre documentos e código.

### 2.2.3. Como seria implmentado?

A criação de um processo no qual irá definir esse padrão. A padronização do código fonte irá trazer uma facilidade na avaliação dos trabalhos apresentados no contexto das disciplinas de MDS e GPP. Novas tecnologias ou tecnologias já existentes devem realizar a ligação de forma que a utilização do usuário seja a mais simples possível.

### 2.2.4. Como saber se a solução proposta funcionou, quais métricas poderiam ser coletadas ?

Métricas como tempo de avaliação e produção do código também podem ser medidas, para fins de coleta de resultado. Quanto menor for o tempo da proposta nova em relação com a atual, melhor é o resultado.

## 2.3 Padronizar Apresentação

### 2.3.1. Como é feito atualmente e qual é o efeieto ?

Os grupos se reunem em uma maratona de apresentações, apresentações nas quais não tem um padrão unificado no qual não possuem as mesmas sequências de informações muito menos seguem um modelo. Isso faz com que os alunos fiquem desgastados, sejam eles os que vão apresentar ou aqueles que vão avaliar.

### 2.3.2. Como poderia ser resolvido?

Um apresentação padronizada contribui para uma avaliação que condiz com o trabalho realizado. O ideal é que a apresentação de um trabalho seja apenas o que o grupo trabalho, nada mais e nada menos que isso. Uma apresentação justa perante ao trabalho realizado. Nos modelos tradicionais nem sempre ocorre de uma apresentação ser a representação do que uma equipe trabalho. A padronização de uma apresentação deixa claro itens nas quais as equipes devem seguir para manter modelo fácil de ser avaliado que condiz com a realidade da equipe. Uma padronização na apresentação garante uma validação bem feita, uma avaliação justa na qual atendem as expectativas do cliente, que no caso são os docentes convidados, responsáveis, idealizadores e clientes dos projetos das disciplinas.

### 2.3.3. Como seria implmentado?

Criação de um processo no qual as equipes possam apresentar de uma maneira padronizada aos clientes  e os mesmos saberiam se seus requisitos foram atendidos. Uma forma da apresentação padronizada, que depende muito em termos tecnologicos, seria a escrita em linguagem natural de testes para o sistema. Sendo que  cliente iria receber a resposta se o teste passou ou não, uma resposta unitária na para a resolução de um requisito do sistema dele.

### 2.3.4. Como saber se a solução proposta funcionou, quais métricas poderiam ser coletadas ?

Métricas de esforço e tempo poderiam ser coletadas tanto para os clientes e docentes, como para os alunos.

## 2.4. Analisar os Padrões de Código, Documentação e Apresentação

### 2.4.1. Como é feito atualmente e qual é o efeieto ?

Atualmente não existe relação analisada entre o código e a documentação. Essa relação ela é contruida na apresentação da disciplina, na avaliação dos monitores e na resolução dos problemas do cliente.

### 2.4.2. Como poderia ser resolvido?

A associação entre padrões de código e documentação, já são quase pré-definidas nos próprios padrões. É necessário que no padrão de documentação esteja associado o código fonte no qual ele está conectado. Bem como no código fonte deve ter uma associação na qual faz a ligação com a documentação. Esses "links" fazem com que a a avaliação seja ágil, conseguindo subir ou descer nas camadas de abstrações, indo do requisito até o código fonte sem perda de tempo. A verificação ficará muito mais fácil com tal associação de documentos e códigos fonte.

### 2.4.3. Como seria implmentado?

Criação de um processo de análise dos padrões usando tecnologias novas e tecnologias já existentes.

### 2.4.4. Como saber se a solução proposta funcionou, quais métricas poderiam ser coletadas ?

Para a verificação do processo é necessário coletar dados do tempo e esforço desprendidos para a avaliação e criação dos documentos do modo atualmente feito. Após coletar o dados de tempo e esforço poderá ser feita uma comparação de perfomace da forma com que os documentos são feitos e avaliados atuamente para o proposta de projeto que será apresentada. Ou seja, existem métricas de tempo e esforço que podem ser coletadas para a consolidação dos resultados.

# 3. Proposta de solução

Uma atividade de manutenção comum e difícil é a integração de componentes ou ferramentas de software existente em um todo consistente e interoperável (DEAN, 2005). Os artefatos gerados no decorrer do processo vão se tornando por diversos motivos, dissonantes com o produto central do software: O código. Dessa forma, surgem diversas soluções para contornar esse problema, que influe em vários aspectos do software. Observe que não está sendo tratado apenas requisitos ou diagramas UML que estão diretamente envolvidos na modelagem do software, mas também, qualquer artefato como por exemplo configurações, manuais e tutoriais para desenvolvedores.

Visto isso, podemos encontrar na literatura alguns esforços para contornar tal problema. Witte (2008), propôs uma abordagem de mineração de texto para analisar documentos em um nível semântico: Uma característica particular de nosso sistema é o uso de ontologias formais durante os processos de análise e como formato de exportação para os resultados. Em combinação com um sistema de análise de código-fonte para preencher partes específicas do código da ontologia, podemos agora representar conhecimento sobre código e documentos em uma única representação unificada.

Porém, ainda segundo Witte (2008), em avaliação aos resultados da sua proposta: Naturalmente, nenhuma ferramenta está preparada para fornecer 100% dos resultados corretos. Em seguida o autor defende o uso de métricas baseada em revisões manuais através de diferentes abordagens. Portanto, apesar de interessante, a solução automatizada conta com problemas como intervalos de confiança na avaliação, e desafios inerentes a Web Semântica (SANTANCHÉ, 2017).

Logo, o que é ambicionado no presente documento, está mais próximo de um processo manual para avaliação do processo de conformidade entre código e documento. Beneduzi (1992), tenta aplicar o conceito de engenharia reversa para atingir consistência do software em vários níveis, partindo do código para conseguir gerar uma documentação que auxilie a revisão de todo software.

Para o autor o objetivo consiste em: produzir documentos de projeto para (1) verificar a consistência com aqueles produzidos pelo designer, (2) fornecer documentos de concepção para manutenção e reutilização se estes não existirem, e (3) substituir os documentos antigos por novos que sejam consistentes com as novas técnicas e metodologias de projeto adotadas ou que sejam adequados como entrada para processos de produção de software utilizando novas tecnologias e Ferramentas (Beneduzi, 1992).

Para tal, o objetivo do trabalho do autor, é definir um paradigma de referência para a criação de processos de Engenharia Reversa capazes de gerar automaticamente informações e documentos no nível de projeto diretamente do código (Beneduzi, 1992, Adaptado). Para tal ele divide o processo em três formas de visualização: Metas, Modelos e ferramentas.
Ao final, a instanciação do processo tem por resultado gráficos de estrutura e diagramas de fluxos de dados. Diferente de Witte (2008), dessa vez o autor defende uma metodologia que tem como priorização o código, tal que os artefatos gerados a partir dele serviriam de insumos para validação de qualquer outro documento utilizado no processo de software. De fato isso é uma solução plausível para o problema especificado em [objetivos específicos](#2-objetivos-especificos).

Outra forma possível de solucionar nosso problema [problema](https://github.com/fga-verival/2017-1Grupo1/wiki/Problema), é utilizando de engenharia de requisitos. O propósito da gerência de requisitos é gerenciar os requisitos (considerando artefatos e componentes) e identificar inconsistências entre requisitos e os planos e artefatos do software (SAYÃO, 2005). Isso inclui código. Uma técnica dentro da Engenharia de Requisitos que pode ser útil ao contexto é a matriz de rastreabilidade dos requisitos. Nesse ponto é importante destacar que existe diferença entre gerência de requisitos com gerência dos requisitos.

Gerência dos Requisitos está associada ao processo de acompanhar a evolução dos requisitos ao longo do processo de desenvolvimento; entre outras atividades, implica em manter registro do status de cada requisito em relação ao desenvolvimento, em relação a modificações aceitas. Já a Gerência por Requisitos, comumente denominada de Gerência de Requisitos, está associada ao processo de controlar todo processo de desenvolvimento tendo como referência a Baseline de requisitos; os requisitos são a base para a definição da arquitetura do sistema, para a implementação propriamente dita, para a geração dos casos de testes e para validação do sistema junto ao usuário(SAYÃO, 2005, ADAPTADO). Nesse caso seria também possível sugerir um processo de gerenciamento dos requisitos que contemplasse a conformidade entre código e documentação utilizada pelos grupos de GPP e MDS, citados no [objetivo geral](#1-objetivo-geral).

Portanto, temos duas soluções plausíveis, um processo de gerência por requisitos e o outro a utilização de um extrator de informações do código que gerasse artefatos através de Engenharia Reversa para atualização de qualquer artefato. Vindos de lados opostos, os dois podem ser eficientes tal que adaptados ao contexto proposto.

## Referências

* DEAN, Jin. CORDY, James. Ontology-Based Software Analysis and Reengineering Tool Integration: The OASIS Service-Sharing Methodology. IEEE. 2005.

* WITTE, R. LI, Q. ZHANG, Y. RILLING, J. Text mining and software engineering: an integrated source code and document analysis approach. IET Software, 2008, 2.

* BENEDUZI, P. Reverse Engineering Processes, Design Document Production, and Structure Charts. Elsevier Science Publishing Co. Inc, 1992.

* SAYÃO, Miriam. Rastreabilidade de requisitos. PUC. Rio de Janeiro, 2005.

* SANTANCHÉ, André. Disponível em: http://www.ic.unicamp.br/~santanch/teaching/ows/ows0405.html. Acesso em: 22 de Abril de 2017.
