# Contexto
Em [problemas](https://github.com/fga-verival/2017-1Grupo1/wiki/Problema) é retratado o desafio das disciplinas de MDS e GPP para manter código consistente com os outros artefatos de software. Tais documentos são mantidos na plataforma digital chamada [Github](https://github.com/about).

Dentre as muitas funcionalidades do github, algumas são de maior impacto no processo de desenvolvimento do contexto tratado neste trabalho, essas são citadas em [definição de funcionalidades](https://github.com/fga-verival/2017-1Grupo1/wiki/Definir-Funcionalidades). Tendo ciência das ferramentas utilizadas, do processo e problemas, em seguida será feito uma analise de soluções para o contexto apresentado.

# Proposta de solução

Uma atividade de manutenção comum e difícil é a integração de componentes ou ferramentas de software existente em um todo consistente e interoperável (DEAN, 2005). Os artefatos gerados no decorrer do processo vão se tornando por diversos motivos, dissonantes com o produto central do software: O código. Dessa forma, surgem diversas soluções para contornar esse problema, que influe em vários aspectos do software. Observe que não está sendo tratado apenas requisitos ou diagramas UML que estão diretamente envolvidos na modelagem do software, mas também, qualquer artefato como por exemplo configurações, manuais e tutoriais para desenvolvedores.

Visto isso, podemos encontrar na literatura alguns esforços para contornar tal problema. Witte (2008), propôs uma abordagem de mineração de texto para analisar documentos em um nível semântico: Uma característica particular de nosso sistema é o uso de ontologias formais durante os processos de análise e como formato de exportação para os resultados. Em combinação com um sistema de análise de código-fonte para preencher partes específicas do código da ontologia, podemos agora representar conhecimento sobre código e documentos em uma única representação unificada.

Porém, ainda segundo Witte (2008), em avaliação aos resultados da sua proposta: Naturalmente, nenhuma ferramenta está preparada para fornecer 100% dos resultados corretos. Em seguida o autor defende o uso de métricas baseada em revisões manuais através de diferentes abordagens. Portanto, apesar de interessante, a solução automatizada conta com problemas como intervalos de confiança na avaliação, e desafios inerentes a Web Semântica (SANTANCHÉ, 2017).

Logo, o que é ambicionado no presente documento, está mais próximo de um processo manual para avaliação do processo de conformidade entre código e documento. Beneduzi (1992), tenta aplicar o conceito de engenharia reversa para atingir consistência do software em vários níveis, partindo do código para conseguir gerar uma documentação que auxilie a revisão de todo software.

Para o autor o objetivo consiste em: produzir documentos de projeto para (1) verificar a consistência com aqueles produzidos pelo designer, (2) fornecer documentos de concepção para manutenção e reutilização se estes não existirem, e (3) substituir os documentos antigos por novos que sejam consistentes com as novas técnicas e metodologias de projeto adotadas ou que sejam adequados como entrada para processos de produção de software utilizando novas tecnologias e Ferramentas (Beneduzi, 1992).

Para tal, o objetivo do trabalho do autor, é definir um paradigma de referência para a criação de processos de Engenharia Reversa capazes de gerar automaticamente informações e documentos no nível de projeto diretamente do código (Beneduzi, 1992, Adaptado). Para tal ele divide o processo em três formas de visualização: Metas, Modelos e ferramentas.
Ao final, a instanciação do processo tem por resultado gráficos de estrutura e diagramas de fluxos de dados. Diferente de Witte (2008), dessa vez o autor defende uma metodologia que tem como priorização o código, tal que os artefatos gerados a partir dele serviriam de insumos para validação de qualquer outro documento utilizado no processo de software. De fato isso é uma solução plausível para o problema especificado em [objetivos específicos](https://github.com/fga-verival/2017-1Grupo1/wiki/Proposta-de-solu%C3%A7%C3%A3o-(Objetivos-Espec%C3%ADficos)).

Outra forma possível de solucionar nosso problema [problema](https://github.com/fga-verival/2017-1Grupo1/wiki/Problema), é utilizando de engenharia de requisitos. O propósito da gerência de requisitos é gerenciar os requisitos (considerando artefatos e componentes) e identificar inconsistências entre requisitos e os planos e artefatos do software (SAYÃO, 2005). Isso inclui código. Uma técnica dentro da Engenharia de Requisitos que pode ser útil ao contexto é a matriz de rastreabilidade dos requisitos. Nesse ponto é importante destacar que existe diferença entre gerência de requisitos com gerência dos requisitos.

Gerência dos Requisitos está associada ao processo de acompanhar a evolução dos requisitos ao longo do processo de desenvolvimento; entre outras atividades, implica em manter registro do status de cada requisito em relação ao desenvolvimento, em relação a modificações aceitas. Já a Gerência por Requisitos, comumente denominada de Gerência de Requisitos, está associada ao processo de controlar todo processo de desenvolvimento tendo como referência a Baseline de requisitos; os requisitos são a base para a definição da arquitetura do sistema, para a implementação propriamente dita, para a geração dos casos de testes e para validação do sistema junto ao usuário(SAYÃO, 2005, ADAPTADO). Nesse caso seria também possível sugerir um processo de gerenciamento dos requisitos que contemplasse a conformidade entre código e documentação utilizada pelos grupos de GPP e MDS, citados no [objetivo geral](https://github.com/fga-verival/2017-1Grupo1/wiki/Objetivo-Geral).

Portanto, temos duas soluções plausíveis, um processo de gerência por requisitos e o outro a utilização de um extrator de informações do código que gerasse artefatos através de Engenharia Reversa para atualização de qualquer artefato. Vindos de lados opostos, os dois podem ser eficientes tal que adaptados ao contexto proposto.

# Referências

DEAN, Jin. CORDY, James. Ontology-Based Software Analysis and Reengineering Tool Integration: The OASIS Service-Sharing Methodology. IEEE. 2005.

WITTE, R. LI, Q. ZHANG, Y. RILLING, J. Text mining and software engineering: an integrated source code and document analysis approach. IET Software, 2008, 2.

BENEDUZI, P. Reverse Engineering Processes, Design Document Production, and Structure Charts. Elsevier Science Publishing Co. Inc, 1992.

SAYÃO, Miriam. Rastreabilidade de requisitos. PUC. Rio de Janeiro, 2005.

SANTANCHÉ, André. Disponível em: http://www.ic.unicamp.br/~santanch/teaching/ows/ows0405.html. Acesso em: 22 de Abril de 2017.

