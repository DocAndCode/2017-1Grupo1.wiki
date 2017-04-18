### Problemática
Atividades de verificação e validação são essenciais no decorrer do processo de desenvolvimento de software. Entretanto, é bastante generalizada a ideia de que só se deve avaliar a qualidade do software ao final do processo através de atividades de testes (JINO; MALDONADO; DELAMARO, 2007). Sendo assim, a existência de defeitos e inconsistências entre a documentação e código do produto, no decorrer do desenvolvimento, é inevitável. Uma vez que só se validará no final do processo.

É importante resaltar a diferencia entre verificação e validação. Verificação tem como objetivo assegurar a consistência, completitude e corretitude do produto em cada fase e entre fases consecutivas do ciclo de vida do software, isto é, verificar se o ciclo de desenvolvimento está sendo utilizado da forma correta. Por outro lado a validação busca assegurar que o produto final corresponda aos requisitos do usuário, isto é, se o produto desenvolvido é o que o cliente espera(Pressman, 2006).

Pode-se atribuir esse fato, que há inconsistências entre a documentação e código do produto, ao fato de que na maioria dos processos de desenvolvimento a validação da conformidade entre documentação e código não tem um atividade definida no decorrer do processo. Sendo assim, um processo com etapas de validação definidas definidas podem resultar em produtos mais coerentes em relação à documentação do projeto.

### Processo genérico de V&V

Segundo a ISO 9001 de 2008 um processo, é um conjunto de atividades que juntas resultam em um produto final. Essas atividades podem consumir recursos, geram resultados finais e/ou parciais, utilização de técnicas e ferramentas para a execução das atividades, cada atividade possui um responsável e possuem a capacidade de ser avaliado, isto é, se o processo está sendo bem executado ou não(JINO; MALDONADO; DELAMARO, 2007).

Um processo de V&V de software, de uma forma genérica, deve primeiramente planejar a validação do produto, ou seja, deve traçar um plano de como cada atividade será realizada, por quem e quando. Também é fundamental o registro dos resultados de cada atividade, realizar o monitoramento e avaliar. Chegando assim à uma conclusão acerca do projeto sendo validado. A figura a seguir apresenta uma forma genérica a sequencia de atividades bases apresentadas anteriormente para a realização de um processo de V&V(Pressman, 2006).

![](imagens/processo.png)

Conforme falado no primeiro parágrafo dessa sessão, é necessário a definição de técnicas à serem utilizadas na execução das atividades do processo. No contexto de V&V pode-se ter duas categorias de técnicas: estáticas(inspeção, walkthrough, revisões, auditorias) e dinâmicas (testes). As técnicas estáticas tem como objetivo analisar a documentação enquanto as técnicas dinâmicas analisam a execução de código(Pressman, 2006).

De uma forma geral um processo de V&V deve ter atividades definidas, bem como suas entradas e saídas, a definição dos métodos que serão utilizados e o registro, monitoramento e analise dos resultados obtidos.

### Aplicações em projetos reais

Conforme foi exposto na sessão anterior, o processo de V&V, segundo a teoria, não é explicado de forma detalhada. Há apenas um direcionamento de como deve ser realizado, levantando-se as macro atividades desse processo. Está sessão traz algumas referências de projetos reais onde ocorreram o estabelecimento de processo de V&V. Assim teremos por base o referências teórico (processo genérico) e um referencial prático para a elaboração do processo proposto nesse trabalho que tem como objetivo garantir a conformidade entre documentação e código.

#### Departamento de energia do EUA

O departamento de energia do Estado Unidos da América desenvolveu um processo de V&V para ser executado nos software desenvolvidos pelo departamento. O diagrama a seguir mostra o fluxo de atividades realizadas deste processo.

![](imagens/us-process.png)


### Referências

* JINO, Mario; MALDONADO, José Carlos; DELAMARO, Marcio Eduardo. Introdução ao Teste de Software, Ed. Campus, 2007 
* Pressman, Roger S.Engenharia de Software, Mcgraw Hill, 2006
* ISO 9001. Quality management systems -- Requirements. 2008. Disponível em <https://www.iso.org/standard/46486.html> acessado em 18 de abril de 2017 ás 18:55