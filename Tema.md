## Sumário

<sub>[1. Problemática](#1-problemática)</sub><br>
<sub>[2. Processo Genérico de Verificação & Validação](#2-processo-gen%C3%A9rico-de-verifica%C3%A7%C3%A3o--valida%C3%A7%C3%A3o)</sub><br>
<sub>[3. Aplicação em Projeto Real](#3-aplicação-em-projeto-real)</sub><br>

----

## Siglas

| Siglas | Significado                                                                                  |
|--------|----------------------------------------------------------------------------------------------|
| ATPR   | Acceptance Test Plan and Results                                                             |
| CRTT   | Change Request Tracking Tool                                                                 |
| DOE    | U.S. Department of Energy                                                                    |
| IEEE   | Institute of Electrical and Electronics Engineers PNNL Pacific Northwest National Laboratory |
| SSEP   | Software Systems Engineering Process TWINS Tank Waste Information Network System             |
| V&V    | Verificação e Validação                                                                      |

# 1. Problemática
Atividades de verificação e validação são essenciais no decorrer do processo de desenvolvimento de software. Entretanto, é bastante generalizada a ideia de que só se deve avaliar a qualidade do software ao final do processo através de atividades de testes (JINO; MALDONADO; DELAMARO, 2007). Sendo assim, a existência de defeitos e inconsistências entre a documentação e código do produto, no decorrer do desenvolvimento, é inevitável. Uma vez que só se validará no final do processo.

É importante resaltar a diferencia entre verificação e validação. Verificação tem como objetivo assegurar a consistência, completitude e corretitude do produto em cada fase e entre fases consecutivas do ciclo de vida do software, isto é, verificar se o ciclo de desenvolvimento está sendo utilizado da forma correta. Por outro lado a validação busca assegurar que o produto final corresponda aos requisitos do usuário, isto é, se o produto desenvolvido é o que o cliente espera(Pressman, 2006).

Pode-se atribuir esse fato, que há inconsistências entre a documentação e código do produto, ao fato de que na maioria dos processos de desenvolvimento a validação da conformidade entre documentação e código não tem um atividade definida no decorrer do processo. Sendo assim, um processo com etapas de validação definidas definidas podem resultar em produtos mais coerentes em relação à documentação do projeto.

# 2. Processo Genérico de Verificação & Validação

Segundo a ISO 9001 de 2008 um processo, é um conjunto de atividades que juntas resultam em um produto final. Essas atividades podem consumir recursos, geram resultados finais e/ou parciais, utilização de técnicas e ferramentas para a execução das atividades, cada atividade possui um responsável e possuem a capacidade de ser avaliado, isto é, se o processo está sendo bem executado ou não(JINO; MALDONADO; DELAMARO, 2007).

Um processo de V&V de software, de uma forma genérica, deve primeiramente planejar a validação do produto, ou seja, deve traçar um plano de como cada atividade será realizada, por quem e quando. Também é fundamental o registro dos resultados de cada atividade, realizar o monitoramento e avaliar. Chegando assim à uma conclusão acerca do projeto sendo validado. A figura a seguir apresenta uma forma genérica a sequencia de atividades bases apresentadas anteriormente para a realização de um processo de V&V(Pressman, 2006).

![](imagens/processo.png)

Conforme falado no primeiro parágrafo dessa sessão, é necessário a definição de técnicas à serem utilizadas na execução das atividades do processo. No contexto de V&V pode-se ter duas categorias de técnicas: estáticas(inspeção, walkthrough, revisões, auditorias) e dinâmicas (testes). As técnicas estáticas tem como objetivo analisar a documentação enquanto as técnicas dinâmicas analisam a execução de código(Pressman, 2006).

De uma forma geral um processo de V&V deve ter atividades definidas, bem como suas entradas e saídas, a definição dos métodos que serão utilizados e o registro, monitoramento e analise dos resultados obtidos.

# 3. Aplicação em Projeto Real

Conforme foi exposto na sessão anterior, o processo de V&V, segundo a teoria, não é explicado de forma detalhada. Há apenas um direcionamento de como deve ser realizado, levantando-se as macro atividades desse processo. Está sessão traz algumas referências de projetos reais onde ocorreram o estabelecimento de processo de V&V. Assim teremos por base o referências teórico (processo genérico) e um referencial prático para a elaboração do processo proposto nesse trabalho que tem como objetivo garantir a conformidade entre documentação e código.

## 3.1 Departamento de Energia dos EUA

O departamento de energia dos Estado Unidos da América desenvolveu um processo de V&V para ser executado nos software desenvolvidos pelo departamento. O diagrama a seguir mostra o fluxo de atividades realizadas deste processo e uma tabela detalhando cada atividade.

![](imagens/us-process.png)

| Resposavel           | ID | Descrição                                                                                                                                                                                                                                                                                                                                                     |
|----------------------|----|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Project Manager      | 1  | Enter the statement of work, change order, or glitch information into the Change Request Tracking Tool (CRTT).                                                                                                                                                                                                                                                |
| Project Manager      | 2  | Determine if the software change (prompted by a statement of work, change order or problem report) requires a formal Acceptance Test Plan and Results (ATPR) and enter the determination in the CRTT. If a formal test plan is required, skip to Step 8. If a formal test plan is not required, complete steps 3 through 7 inclusive.                         |
| Project Manager      | 3  | Assign programming of the software changes to a programmer.                                                                                                                                                                                                                                                                                                   |
| Programmer           | 4  | Complete programming and perform unit testing.                                                                                                                                                                                                                                                                                                                |
| Programmer           | 5  | Notify the Independent Reviewer that programming and unit testing are complete.                                                                                                                                                                                                                                                                               |
| Independent Reviewer | 6  | Review each task performed by the Programmer, updating the CRTT as appropriate. Complete acceptance testing, documenting the results as indicated in Attachment B.                                                                                                                                                                                            |
| Independent Reviewer | 7  | Enter the date of verification, verifier and the verification information of Step 6 into the appropriate place in the CRTT log. Procedure ends with this step.                                                                                                                                                                                                |
| Project Manager      | 8  | Assign programmer and Independent Reviewer to complete and unit test the changes.                                                                                                                                                                                                                                                                             |
| Independent Reviewer | 9  | Complete ATPR per template Attachment C and submit to Project Manager for approval. In the case where CH2MHill subject matter expert(s) will perform independent testing to verify results, the programmer will act as the Independent Reviewer in that he/she will document the test results in the ATPR.                                                    |
| Project Manager      | 10 | Resolve comments and concerns with Independent Reviewer and Programmer as needed and Approve ATPR.                                                                                                                                                                                                                                                            |
| Programmer           | 11 | Complete programming and unit testing of changes.                                                                                                                                                                                                                                                                                                             |
| Independent Reviewer | 12 | Submit ATPR and code to Tester per protocols in the Software Configuration Management Plan for acceptance testing.                                                                                                                                                                                                                                            |
| Tester               | 13 | Complete acceptance testing and document on the ATPR form prepared in Step 9. If any tests fail, have the programmer make appropriate programming corrections, or correct test procedures, and rerun the tests. Indicate on the test forms or tables in ink the initials of the tester, the date of successful retest, and the notation that the test passed. |
| Tester               | 14 | Sign the ATPR and forward to Project Manager.                                                                                                                                                                                                                                                                                                                 |
| Quality Engineer     | 15 | Review and approve the ATPR, resolving comments with the Tester as needed.                                                                                                                                                                                                                                                                                    |
| Project Manager      | 16 | Maintain a file copy of the completed and approved ATPR.                                                                                                                                                                                                                                                                                                      |

## Referências

* JINO, Mario; MALDONADO, José Carlos; DELAMARO, Marcio Eduardo. Introdução ao Teste de Software, Ed. Campus, 2007
* Pressman, Roger S.Engenharia de Software, Mcgraw Hill, 2006
* ISO 9001. Quality management systems -- Requirements. 2008. Disponível em <https://www.iso.org/standard/46486.html> acessado em 18 de abril de 2017 ás 18:55
* U.S. Department of Energy. Software Verification and Validation Procedure. 2008
