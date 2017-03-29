# Introdução

Dada a popularização de sistemas de software, e o fato deles se tornarem cada vez maiores e mais complexos, a garantia de qualidade nesses sistemas é um grande desafio. Uma forma de garantir a qualidade do produto é tratar de problemas o mais cedo possível, ou seja, assim que eles aparecem e não adiando até o final do desenvolvimento, pois quanto mais tarde o problema é descoberto maior é custo de sua correção.

Na tentativa de diminuir o retrabalho e melhorar a qualidade dos produtos, uma abordagem que tem se mostrado eficiente e de baixo custo para encontrar defeitos, reduzindo o retrabalho e melhorando a qualidade dos produtos é a revisão dos artefatos produzidos ao longo do processo de desenvolvimento de software. Inspeção de software é um tipo particular de revisão que pode ser aplicado a todos os artefatos de software e possui um processo de detecção de defeitos rigoroso e bem definido.

# Conceito

Inspeções representam um tipo de revisões formais por pares, ou peer reviews, as quais são técnicas de análise para avaliação de forma, estrutura e conteúdo de um documento, código fonte ou outro produto de trabalho. Essa técnica é realizada por um grupo de pessoas que têm o mesmo perfil (daí “pares”) do autor do produto a ser revisado, a fim de identificar discrepâncias do produto com base em padrões e especificações.

Têm o objetivo principal de identificação e remoção de defeitos. É obrigatória a geração de uma lista de defeitos, com classificação padronizada, requerendo-se a ação dos autores para remoção desses defeitos. Em geral, são aplicadas aos artefatos de desenho, implementação e testes, focalizando a correção destes em relação aos respectivos padrões e especificações. Geralmente as inspeções enfocam o código-fonte, mas qualquer representação legível do software, como seus requisitos ou um modelo de projeto, pode ser inspecionado. Quando se inspeciona um sistema, você usa o conhecimento do sistema, seu domínio de aplicação e a linguagem de programação ou o modelo de projeto para se descobrir erros.

Em outras palavras, inspeção é um método formal de revisão por pares, onde um grupo de “pares”, incluindo o autor, se reúne para examinar um determinado produto de trabalho. O produto de trabalho é, tipicamente, submetido à inspeção quando o autor acredita que o mesmo foi concluído ou está pronto para ser “promovido” a uma próxima fase ou atividade do ciclo de vida. O foco da inspeção é a identificação de defeitos, com base em preparação prévia dos participantes. Vale salientar que métricas devem ser coletadas e utilizadas para determinar critérios de entrada para a reunião de inspeção, assim como para serem consideradas no processo de melhoria.

O resultado final de uma inspeção deve ser um dos seguintes:

* Material aceito sem modificações;
* Material aceito com pequenas modificações (não será necessária nova revisão técnica para o resultado do projeto em pauta, colocando-se um dos membros da revisão técnica à disposição do gerente do projeto para uma revisão informal das modificações);
* Material rejeitado para profundas modificações (haverá necessidade de nova revisão após serem feitas as modificações sugeridas);
* Material rejeitado para reconstrução (será necessária nova confecção do material);
* A revisão não foi completada (foi necessário cancelar ou interromper a reunião de revisão e uma nova revisão será marcada).

Na ausência de consenso para a classificação dos defeitos, prevalece o pior status proposto pelos revisores. Recomendam-se as seguintes diretrizes:

* Nas inspeções de projeto, violações dos requisitos levam, obrigatoriamente, à rejeição;
* Nas inspeções de implementação, violações do desenho levam, obrigatoriamente, à rejeição;
* Violações não justificadas de padrões pertinentes ao material levam, normalmente, à rejeição;
* Defeitos de forma (português, estética, falta de uniformidade de apresentação) levam, normalmente, à aceitação, com pequenas modificações, exceto no caso de documentos de usuário, caso em que levam à rejeição.

Inspeção de software é um tipo particular de revisão que pode ser aplicado a todos os artefatos de software e possui um processo de detecção de defeitos rigoroso e bem definido.

Em outras palavras, a revisão dos artefatos produzidos ao longo do processo de desenvolvimento de software é uma abordagem que tem se mostrado eficiente e de baixo custo para encontrar defeitos, reduzindo o retrabalho e melhorando a qualidade dos produtos.

De forma resumida, o processo tradicional de inspeção envolve o planejamento da inspeção, indivíduos revisando um determinado artefato, um encontro em equipe para discutir e registrar os defeitos, a passagem dos defeitos para o autor do artefato para que possam ser corrigidos e uma avaliação final sobre a necessidade de uma nova inspeção.

Para compreender melhor como funciona o processo, é necessário que alguns conceitos sejam definidos:

* **Erro**: É um defeito cometido por um indivíduo ao tentar entender uma determinada informação, resolver um problema ou utilizar um método ou uma ferramenta;
* **Defeito (ou Falta)**: É uma manifestação concreta de um erro num artefato de software. Um erro pode resultar em diversos defeitos;
* **Falha**: É o comportamento operacional do software diferente do esperado pelo usuário. Uma falha pode ter sido causada por diversas faltas e algumas faltas podem nunca causar uma falha.

Para obter uma classificação para os defeitos encontrados nas revisões (as faltas), partimos do fato de que todos os artefatos gerados durante o desenvolvimento de software utilizam como base o documento de requisitos ou artefatos gerados a partir deste. Desta forma, as classes de defeito seriam os tipos de defeito presentes em documentos de requisitos acrescidos dos tipos de defeitos introduzidos pela transformação de artefatos ao longo do desenvolvimento de software.

Um padrão IEEE (IEEE 830, 1998), que recomenda práticas para especificação de requisitos de software, define atributos de qualidade que um documento de requisitos deve possuir. Foi considerado que a falta de qualquer um destes atributos constituiria um tipo de defeito. Assim, a seguinte taxonomia foi definida:

* **Omissão**:
	1. Algum requisito importante relacionado à funcionalidade, ao desempenho, às restrições de projeto, ao atributo, ou à interface externa não foi incluído;
	1. Não está definida a resposta do software para todas as possíveis situações de entrada de dados;
	1. Faltam seções na especificação de requisitos;
	1. Faltam referências de figuras, tabelas, e diagramas;
	1. Falta definição de termos e unidades de medidas.
* **Ambiguidade**: Um requisito tem várias interpretações devido a diferentes termos utilizados para uma mesma característica ou vários significados de um termo para um contexto em particular.
* **Inconsistência**: Dois ou mais requisitos são conflitantes.
* **Fato Incorreto**: Um requisito descreve um fato que não é verdadeiro, considerando as condições solicitas para o sistema.
* **Informação Estranha**: As informações fornecidas no requisito não são necessárias ou mesmo usadas.
* **Outros**: Outros defeitos como a inclusão de um requisito numa seção errada do documento.

Estas classes genéricas de defeitos podem ser divididas em classes mais específicas, dependendo da necessidade. Além disto, esta classificação não pretende ser definitiva e cada organização pode acrescentar mais tipos de defeito de acordo com suas necessidades.

# O Processo de Inspeção de Software

FAGAN (1976) desenvolveu o processo tradicional de inspeção de software, uma forma detalhada de se realizar uma revisão. Neste processo, existem seis atividades principais:

1. **Planejamento**: Um usuário, desempenhando o papel de moderador da inspeção, define o contexto da inspeção (descrição da inspeção, técnica a ser utilizada na detecção de defeitos, documento a ser inspecionado, autor do documento, entre outros), seleciona os inspetores e distribui o material a ser inspecionado.
1. **Apresentação**: Os autores dos artefatos a serem inspecionados apresentam as características destes. Esta fase pode ser omitida se os inspetores possuem conhecimento sobre o projeto e os artefatos que devem ser inspecionados.
1. **Preparação**: Os inspetores estudam os artefatos individualmente, e eventualmente fazem anotações sobre estes produzindo uma lista de discrepâncias. O fornecimento de técnicas de leitura pode facilitar a execução desta tarefa.
1. **Reunião**: Uma reunião em equipe ocorre, envolvendo o moderador, os inspetores e os autores do documento. Discrepâncias são discutidas, e classificadas como defeito ou falso positivos. A decisão final sobre a classificação de uma discrepância sendo discutida é do moderador. A solução dos defeitos não é discutida durante a reunião, que não deve exceder duas horas, uma vez que após este tempo a concentração e a capacidade de análise dos inspetores costuma reduzir drasticamente. No caso em que uma reunião precisar de mais de duas horas, é sugerido que o trabalho de inspeção continue no próximo dia.
1. **Retrabalho**: O autor corrige os defeitos encontrados pelos inspetores e confirmados pelo moderador.
1. **Continuação**: O material corrigido pelos autores é repassado para o moderador, que faz uma análise da inspeção como um todo e re-avalia a qualidade do artefato inspecionado. Ele tem a liberdade de decidir se uma nova inspeção deve ocorrer ou não.

Entre as características deste processo, temos que ele pode ser aplicado a todos os artefatos produzidos ao longo do processo de desenvolvimento, permitindo a utilização de técnicas de leitura de artefatos específicos na atividade de preparação individual. Além disso, ele possui uma estrutura rígida, com aspectos colaborativos, onde papéis, atividades e os relacionamentos entre atividades estão bem definidos.

## A Reorganização do Processo de Inspeção

Baseados em diversos estudos experimentais sobre inspeções de software SAUER et al., (2000) propuseram uma reorganização do processo tradicional de inspeção. Essa reorganização visa a adequação do processo tradicional a inspeções com reuniões assíncronas e equipes geograficamente distribuídas. Assim, mudanças para reduzir o custo e o tempo total para a realização deste tipo de inspeção foram introduzidas. Este projeto alternativo para inspeções de software mantém a estrutura rígida e os aspectos colaborativos do processo tradicional e consiste basicamente em substituir as atividades de preparação e de reunião do processo tradicional por três novas atividades seqüenciais: detecção de defeitos, coleção de defeitos e discriminação de defeitos. Estas atividades podem ser descritas da seguinte forma:

* **Detecção de Defeitos**: Cada um dos inspetores selecionados pelo moderador no planejamento realizará uma atividade de detecção de defeitos. A principal tarefa desta atividade consiste em buscar defeitos no documento a ser inspecionado e assim produzir uma lista de discrepâncias.
* **Coleção de Defeitos**: O moderador agrupa as listas de discrepâncias dos inspetores. Esta atividade envolve eliminar discrepâncias repetidas (encontradas por mais de um inspetor), mantendo só um registro para cada discrepância.
* **Discriminação de Defeitos**: O moderador, o autor do documento e os inspetores discutem as discrepâncias de forma assíncrona. Durante esta discussão, algumas discrepâncias serão classificadas como falso positivo e outras como defeito. Os falso positivos serão descartados e os defeitos serão registrados em uma lista de defeitos, que então será passada para o autor para que a correção possa ocorrer.

Este processo permite a utilização de um número grande de inspetores em paralelo para a detecção de defeitos e, assim, aumentar a probabilidade de se encontrar defeitos difíceis de serem encontrados. Um grande número de inspetores tem um efeito no custo, mas não no tempo de detecção de defeitos e não implicará em problemas de coordenação, afinal discrepâncias encontradas por mais de um inspetor são encaminhadas diretamente para a atividade de retrabalho e as discrepâncias encontradas por apenas um inspetor não precisam ser discutidas necessariamente por todos os inspetores.

### Atores

O processo de inspeção é realizado por uma equipe composta por desenvolvedores e também por mais participantes, que realizam os seguintes papéis:

* **Autor**: é o próprio desenvolvedor do artefato que será inspecionado;
* **Moderador**: é quem lidera a inspeção e as reuniões;
* **Redator**: é quem relata os defeitos encontrados e as soluções sugeridas durante a inspeção;
* **Inspetor**: membros da equipe que tentam encontrar erros no produto.

### Aspectos Abordados

A inspeção pode ser feita tanto em produtos de software como em projetos de software, depende do aspecto que será analisado durante a revisão. Podemos classificar dois tipos básicos de revisão de acordo com os aspectos analisados:

* **Inspeção de Documentos de Requisitos**: analisa documentos de requisitos encontrando erros enquanto eles são mais fáceis e baratos de serem corrigidos.
* **Inspeção de Código-Fonte**: Visa a encontrar defeitos no código-fonte, realizando uma análise estática do código. Tornam os programas menos complexos, pois os subprogramas são escritos em um estilo consistente e obedecem padrões estabelecidos, além disso o desenvolvimento de sistemas torna-se transparente, a estimativa e o planejamento tornam-se mais confiáveis e facilita a manutenção, com o desenvolvimento de sistemas mais compreensíveis e bem documentados.
* **Inspeção de Documentos de Processos**: Os processos de software são a base para um produto de qualidade e precisam ser inspecionados para aumentar a qualidade do produto entregue, bem como reduzir o tempo e identificar partes não bem executadas.

### Tipos de Defeitos Encontrados em Cada Aspecto

A inspeção em documentos de requisitos pode revelar inúmeros defeitos, podemos classificá-los como segue:

* **Defeito de Omissão**: informações necessárias ao sistema são omitidas, como exemplo a omissão de uma funcionalidade ou da capacidade de desempenho do sistema.
* **Defeito de Fato Incorreto**: há informações nos artefatos do sistema que são contraditórios com o domínio da aplicação.
* **Defeito de Inconsistência**: a informação aparece mais de uma vez no artefato e de forma diferente em cada aparição causando incoerência.
* **Defeito de Ambiguidade**: a informação leva a múltiplas interpretações.
* **Defeito de Informação Estranha**: uma informação que aparece no artefato e embora esteja relacionada ao domínio, não é necessária para o sistema em questão.

Os defeitos encontrados no código fonte podem ser classificados em:

* **Defeitos de Omissão**: causado pelo esquecimento de algum elemento no programa, como um comando que atribui valor a uma variável por exemplo.
* **Defeitos de Comissão**: um segmento de código incorreto, quando, por exemplo, um operador aritmético errado é usado em uma expressão.
* **Defeitos de Inicialização**: inicialização incorreta de uma estrutura de dados.
* **Defeitos de Computação**: qualquer computação incorreta para a geração do valor de uma variável.
* **Defeito de Controle**: causa a execução de um caminho de controle errado para um valor de entrada.
* **Defeito de Interface**: quando um módulo usa ou faz suposições sobre dados que não fazem parte de seu escopo.
* **Defeitos de Dados**: uso incorreto de uma estrutura de dados.
* **Defeitos Cosmético**: erros de ortografia e gramática.

# Benefícios da Aplicação de Inspeções de Software

O esforço gasto por organizações de software com retrabalho pode variar em média entre 40% e 50% do esforço total do desenvolvimento de um projeto.

O retrabalho tende a aumentar na medida em que o desenvolvimento progride. Uma das razões para isto é o aumento no esforço para corrigir defeitos nas atividades finais do processo de desenvolvimento.

Logo, um dos maiores benefícios de se utilizar inspeções de software é a detecção de defeitos nas fases iniciais do processo de desenvolvimento de software, facilitando a correção destes defeitos com menor esforço e custo. Desta forma, de acordo com (JONES, 1991), o esforço com retrabalho é reduzido em média para 10% a 20% do esforço total de desenvolvimento. Esta redução no retrabalho pode implicar em melhorias significativas para a produtividade de software. De acordo com (BOEHM et al., 2000) a maior redução de esforço é gerada pela melhoria de maturidade de processos de software, arquiteturas de software e gerência de riscos é proveniente da redução do retrabalho. Resultados experimentais mostram como este benefício pode afetar as variáveis esforço, produtividade, tempo e custo, mencionadas na seção anterior:

* **Esforço**: o departamento de desenvolvimento da Ericsson em Oslo, Noruega, calculou uma redução bruta do esforço total de desenvolvimento em 20% aplicando inspeções. Além disto, resultados de estudos mostram que a introdução de inspeções de projeto pode reduzir o esforço com retrabalho em 44%.
* **Produtividade**: de acordo com (GILB e GRAHAM, 1993), inspeções aumentam a produtividade de 30% a 50%;
* **Tempo**: de acordo com (GILB e GRAHAM, 1993), inspeções reduzem o tempo de desenvolvimento de 10% a 30%;

A aplicação de inspeções de forma bem planejada pode trazer diversos outros benefícios:

* **Aprendizado**: Inspetores experientes podem tentar detectar padrões de como os defeitos ocorrem e definir diretrizes que ajudem na detecção destes. Além disso, bons padrões de desenvolvimento podem ser observados durante a inspeção, sendo possível sua descrição como melhores práticas para a organização.

* **Integração Entre Processos de Detecção e de Prevenção de Defeitos**: Saber onde e quando os defeitos ocorrem pode ajudar a estabelecer planos de contingência que evitem a sua ocorrência.

* **Produtos Mais Inteligíveis**: Os autores dos diversos artefatos, sabendo que estes serão inspecionados, passarão a produzir artefatos de uma forma que sua compreensão seja facilitada. A produção de artefatos mais inteligíveis, além de facilitar a inspeção, trará benefícios para as fases seguintes do processo de desenvolvimento, incluindo principalmente a fase de manutenção.

* **Dados Defeituosos Ajudam a Melhorar o Processo de Software do Projeto**: Analisando a causa dos defeitos encontrados é possível fazer ajustes no processo para evitar a ocorrência de defeitos deste mesmo tipo.

Três vantagens principais da inspeção sobre o teste:

* **Durante os Testes, Erros Podem Mascarar (Ocultar) Outros Erros**: Uma vez que um erro é descoberto, você nunca pode estar seguro de se outras anomalias de saída são devidas a um novo erro ou se são efeitos colaterais do erro original. Pelo fato de a inspeção ser um processo estático, você não precisa se preocupar com interações entre os erros. Consequentemente, uma única sessão de inspeção pode descobrir muitos erros de um sistema.
* **Versões Incompletas de Um Sistema Podem Ser Inspecionadas Sem Custos Adicionais**: Se um programa está incompleto, você precisa desenvolver conjuntos de testes especializados para as partes disponíveis. Isso obviamente acrescenta custos adicionais ao sistema.
* **Assim Como Procurar Defeitos de Programas, Inspeção Pode Também Considerar Atributos de Qualidade Mais Amplos de Um Programa**: Como conformidade com padrões, portabilidade e facilidade de manutenção. Você pode procurar por ineficiências, algoritmos inapropriados e estilo de programação “pobre” que poderiam tornar difíceis a manutenção e a atualização de sistema.

Inspeções são uma ideia antiga. Tem havido vários estudos e experimentos que têm demonstrado que as inspeções são mais eficientes para descobrir defeitos do que teste de programas. Fagan (Fagan, 1986) relatou que mais de 60% dos erros em um programa podem ser detectados usando-se inspeções informais de programa. Mill et al. (Mills, et al., 1987) sugerem que um abordagem mais formal para inspeção baseada em argumentos de correção pode detectar mais de 90% do erros de um programa. Selby e Basili (Selby, et al. 1987) compararam, empiricamente, a eficiência das inspeções e dos testes. Eles constataram que a revisão estática de código era mais eficiente e menos dependiosa do que teste de defeitos no descobrimento de defeitos de programas. Gilb e Graham (Gilb e Graham, 1993) constataram também que isso era verdadeiro.

# Parâmetros de Inspeção

Na literatura, não foram encontrados parâmetros que definam e rotulem que uma inspeção foi realizada de maneira correta. Porém, existem artigos que relatam a experiência de diversas inspeções de software, suas dificuldades em aplicá-las e pontos que poderiam ser melhorados. Dentre esses, no artigo (Kalinowski, Marcos, et al. "Inspeções de requisitos de software em desenvolvimento incremental: Uma experiência prática." Anais do SBQS 2007), é relatada a experiência da institucionalização do processo de inspeção aplicada a requisitos de software, utilizando apoio de uma ferramenta em um projeto de software que segue o ciclo de vida incremental. 

Nesse referido artigo, é realizada a inspeção de requisitos em 3 módulos MSL (Módulo de Solicitações), MGU(Módulo de Gestão de Usuários) e MPT (Módulo de Protocolos), utilizando-se de 7 pessoas, 1 moderador, 1 autor e 5 inspetores (2 especialistas no domínio do cliente, 2 desenvolvedores/projetistas e 1 planejador de testes). É possível concluir a partir do experimento, que a inspeção não foi bem sucedida em alguns casos, como na identificação de defeitos específicos, visto que a maior dificuldade foi o inspetor não ser especialista da área que estava avaliando, e isso gerou a não identificação de alguns defeitos nos requisitos. Outro ponto que é ressaltado no artigo é sobre a questão de técnicas de leitura especificas que não foram utilizadas, como o checklist.

Sendo assim, é possível concluir que para realizar uma inspeção considerada satisfatória é necessário alinhar dois pontos: Processo e Atores do Processo.
No primeiro ponto, é de suma importância que o processo seja bem definido e seguido de forma metódica, visto que a não aplicação correta desse processo, pode gerar a não identificação de defeitos ao longo do ciclo. Já no segundo ponto, a escolha dos atores que irão participar também se mostra algo essencial para realizar uma inspeção de sucesso, principalmente no que diz respeito ao ator Inspetor. Pois é ele quem irá de fato, identificar os defeitos no produto de software, e caso ele não seja especialista da área que está avaliando em questão, o resultado da inspeção fica sujeito a falhas.   

# Ferramentas de Apoio ao Processo de Inspeção

Entre as ferramentas que apóiam a coordenação e as diversas atividades do processo de inspeção que tem sido efetivamente avaliadas e utilizadas recentemente na indústria de software destacamos as seguintes: GRIP (GRoupware supported Inspection Process), IBIS (Internet Based Inspection System) e ISPIS (Infra-estrutura de Suporte ao Processo de Inspeção de Software). Esta última sendo tecnologia nacional desenvolvida na COPPE/UFRJ, em processo de registro junto ao INPI. Uma descrição destas ferramentas se encontra a seguir:

**GRIP** (Grünbacher et al., 2003). Nasceu da iniciativa de se adaptar um sistema COTS (Commercial Off-The-Shelf) de apoio a trabalho colaborativo (GSS) (Groupware Support System) para realizar inspeções em requisitos de software. Assim, GRIP fornece um framework e ferramentas colaborativas para a realização de inspeções assíncronas com equipes geograficamente distribuídas. GRIP fornece suporte a um processo próprio de inspeção que envolve quatro atividades: planejamento, inspeção individual, reunião assíncrona, e avaliação da inspeção. A ferramenta não fornece apoio a técnicas específicas de detecção de defeitos, apenas ad-hoc. Uma taxonomia é fornecida junto com o artefato a ser inspecionado. Os elementos desta taxonomia representam, de forma hierárquica, os tópicos abordados no artefato a ser inspecionado. As discrepâncias dos inspetores são então agrupadas de acordo com os elementos da taxonomia. Assim, uma discrepância na descrição do caso de uso Mantendo Usuário poderia ser adicionada utilizando a seguinte navegação pela taxonomia: Requisitos Funcionais > Casos de Uso > Mantendo Usuário > Descrição. Os artefatos em si são lidos na ferramenta mais conveniente ao inspetor. Desta forma, GRIP é capaz de lidar com diferentes tipos de artefato, bastando que uma taxonomia para o artefato seja criada descrevendo sua estrutura. Na reunião GRIP fornece apoio para a classificação das discrepâncias que de acordo com um estudo experimental, mostrou reduzir o esforço da reunião e apoiar a classificação correta de discrepâncias;

**IBIS** (LANUBILE et al., 2003). Utiliza a web em conjunto com notificações por e-mail para apoiar inspeções assíncronas com equipes geograficamente distribuídas. IBIS visa explicitamente apoiar a reorganização do processo de inspeção proposta em SAUER et al. (2000) e permitir a sua realização de forma sistematizada. IBIS não limita o tipo de artefato a ser inspecionado e na detecção de defeitos atualmente permite apenas a utilização das técnicas ad-hoc e de checklists. Na reunião de inspeção desta proposta as discrepâncias encontradas na detecção de defeitos são tratadas como tópicos de discussão, onde mensagens podem ser acrescentadas e o moderador pode realizar a classificação das discrepâncias como defeito ou falso positivo. IBIS não fornece apoio aos pontos de tomada de decisão do processo de inspeção, sendo as atividades de planejamento e de continuação do processo tratadas como simples cadastros, sem apoio para a realização de suas tarefas. IBIS tem sido utilizada em estudos experimentais recentes para obter conhecimento na área de inspeções de software e para avaliar aspectos da reorganização do processo de inspeção;

**ISPIS** (KALINOWSKI e TRAVASSOS, 2004). Esta ferramenta também visa apoiar a reorganização do processo de inspeção proposta em SAUER et al. (2000). Entretanto, ISPIS foi desenvolvida utilizando uma metodologia experimental, levando em consideração conhecimento a respeito de inspeções de software selecionado criteriosamente, dando preferência a conhecimento efetivamente avaliado. ISPIS é a única ferramenta que possibilita o uso automatizado deste conhecimento sem que a equipe de inspeção precise adquiri-lo através de revisões bibliográficas e aplicá-lo manualmente. Assim, os pontos de tomada de decisão do processo são apoiados por resultados de técnicas de estimativa e dados quantitativos representando a realidade da própria organização. ISPIS pode ser utilizada para coordenar e apoiar a inspeção de qualquer tipo de artefato de software (documentos de requisitos, de projeto, código, etc) e, opcionalmente, faz uso de um mecanismo de integração para se comunicar com ferramentas de detecção de defeitos existentes para artefatos específicos. Outra característica da ferramenta é permitir reuniões de inspeção tanto síncronas quanto assíncronas. As inspeções com reuniões assíncronas se adequam ao contexto de desenvolvimento global de software. Assim, ISPIS pôde, por exemplo, ser utilizada com sucesso em inspeções com participantes distribuídos entre Rio de Janeiro, Nova Iorque e Londres. A ferramenta tem ainda sido utilizada para a realização de projetos na indústria. Por representar o estado da arte a respeito de inspeções de software, ISPIS resultou em artigos científicos em conferências renomadas. Sua aplicabilidade na indústria permitiu ainda publicações sob forma de relatos de experiência.
