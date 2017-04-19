## Issues

### Contexto
No _GitHub_ existe uma seção muito importante  e útil para qualquer projeto de desenvolvimento de software. As _Issues_ são basicamente questões do projeto que podem assumir os estados de aberta ou fechada. A cada issue, podem ser associadas labels que servem de indicadores explicativos. Além disso, issues podem ser atribuídas a um responsável que contribui para um determinado projeto e ainda podem estar relacionadas à _milestones_(marcos) do projeto.

### Vantagem e desvantagens
As issues são muito úteis com questões relacionadas a código, como podemos ver em diversos repositórios de código aberto. Elas proveem de forma fácil e organizada a cooperação entre colaboradores e usuários para soluções de problemas. Dentro de uma issue é possível referenciar outras issues, pessoas, ramos do projeto, bem como requisições de contribuições, conhecidas por _Pull Request (PR)_.

Apesar das diversas funcionalidades das issues, não existe ainda uma integração delas com a wiki, o que complica a situação do processo.

### Exemplos reais

Projetos de código aberto usam muito essa funcionalidade do github alguns exemplos:

- [Hystrix](https://github.com/Netflix/Hystrix)
- [Kuniri](https://github.com/Kuniri/kuniri)
- [Vraptor4](https://github.com/caelum/vraptor4)

## Wiki

### Contexto
A wiki do _GitHub_ é onde as informações de longo termo relacionadas ao projeto são mantidas. As wikis são páginas colaborativas para documentar o projeto, como é o seu processo de desenvolvimento, os princípios que envolvem esse projeto e como usar, mais informações da wiki podem ser encontradas em [1].

### Vantagens e Desvantagens
As Wikis podem ser escritas em diversas linguagens de marcação como o Markdown[2] e o Rdoc[3], ainda é possível criar um menu lateral que exibe páginas de forma organizada. Entretanto, além dos links que podem ser usados, no wiki não existe uma funcionalidade especifica para acompanhar ou relacionar as pages com outras funcionalidades como _issues_ ou _PRs_. É um recurso bem independente dentre as funções nativas.

### Exemplos reais

Alguns projetos populares que usam o recurso da Wiki no github podem ser encontrados no seguinte link: 

https://github.com/showcases/projects-with-great-wikis


## Pull Request

### Contexto

_Pull request(PR)_ é uma forma de colocar as modificações dentro do código do projeto em evidência para que os demais colaboradores possam ver, avaliar e opinar mais mudanças. Em projetos grandes, costuma-se ter a política de que toda alteração de código devem passar por um PR.

### Vantagens e Desvantagens

O PR é uma forma transparente de manter a colaboração de código do projeto. A funcionalidade conta com referência de issues, marcação de texto, atribuição de responsáveis, visualização de código, comentário de código por linha, comentário geral, entre outras. Bem como a wiki, não existe além dos hiperlinks, uma forma de referenciar a wiki, o que desvincula a motivação desse mapeamento.

### Exemplos Reais

Muitos projetos utilizam essa funcionalidade, alguns deles:

- [Prezento](https://github.com/mezuro/prezento/pulls)
- [Angular](https://github.com/angular/angular/pulls)
- [Ubuntu](https://github.com/ubuntu/ubuntu-make/pulls)

## README

### Contexto
A intenção de uma _README_ é para rapidamente orientar os leitores sobre o que o seu projeto pode realizar. Ajuda a comunicar as expectativas do projeto e manter contribuidores. Normalmente um _README_ possui as seguintes informações:

* O que o projeto realiza
* Porque o projeto é útil
* Como os usuários podem contribuir com o projeto
* Onde os usuários podem buscar ajuda para com o seu projeto
* Quem mantém e contribui com o projeto

## Referências

[1] https://help.github.com/articles/about-github-wikis/

[2] https://daringfireball.net/projects/markdown/

[3] https://rdoc.github.io/rdoc/index.html