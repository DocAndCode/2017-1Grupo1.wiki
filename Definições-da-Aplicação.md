## Sumário

<sub>[1. Github - Funcionalidades Nativas](#1-github---funcionalidades-nativas)</sub><br>
<sub>[2. Github - Extensões](#2-github---extens%C3%B5es)</sub><br>

----

## Siglas

| Siglas | Significado |
|--------|-------------|
| PR | _Pull Requests_ |

# 1. Github - Funcionalidades Nativas

## 1.1. Issues

### 1.1.1. Contexto

No _GitHub_ existe uma seção muito importante  e útil para qualquer projeto de desenvolvimento de software. As _Issues_ são basicamente questões do projeto que podem assumir os estados de aberta ou fechada. A cada issue, podem ser associadas labels que servem de indicadores explicativos. Além disso, issues podem ser atribuídas a um responsável que contribui para um determinado projeto e ainda podem estar relacionadas à _milestones_(marcos) do projeto.

### 1.1.2. Vantagem e desvantagens

As issues são muito úteis com questões relacionadas a código, como podemos ver em diversos repositórios de código aberto. Elas proveem de forma fácil e organizada a cooperação entre colaboradores e usuários para soluções de problemas. Dentro de uma issue é possível referenciar outras issues, pessoas, ramos do projeto, bem como requisições de contribuições, conhecidas por _Pull Request_ (PR).

Apesar das diversas funcionalidades das issues, não existe ainda uma integração delas com a wiki, o que complica a situação do processo.

### 1.1.3. Exemplos reais

Projetos de código aberto usam muito essa funcionalidade do github alguns exemplos:

- [Hystrix](https://github.com/Netflix/Hystrix)
- [Kuniri](https://github.com/Kuniri/kuniri)
- [Vraptor4](https://github.com/caelum/vraptor4)

## 1.2. Wiki

### 1.2.1. Contexto

A [Wiki](https://help.github.com/articles/about-github-wikis/) do _GitHub_ é onde as informações de longo termo relacionadas ao projeto são mantidas. As Wikis são páginas colaborativas para documentar o projeto.

### 1.2.2. Vantagens e Desvantagens

As Wikis podem ser escritas em diversas linguagens de marcação como o [Markdown](https://daringfireball.net/projects/markdown/) e o [Rdoc](https://rdoc.github.io/rdoc/index.html), ainda é possível criar um menu lateral que exibe páginas de forma organizada. Entretanto, além dos links que podem ser usados, no wiki não existe uma funcionalidade especifica para acompanhar ou relacionar as pages com outras funcionalidades como _issues_ ou _PRs_. É um recurso bem independente dentre as funções nativas.

### 1.2.3. Exemplos reais

Alguns projetos populares que usam o recurso da Wiki no github podem ser encontrados no seguinte link:

- [Showcases de Wikis](https://github.com/showcases/projects-with-great-wikis)

## 1.3. Pull Request

### 1.3.1. Contexto

_Pull request_ (PR) é uma forma de colocar as modificações dentro do código do projeto em evidência para que os demais colaboradores possam ver, avaliar e opinar mais mudanças. Em projetos grandes, costuma-se ter a política de que toda alteração de código devem passar por um PR.

### 1.3.2. Vantagens e Desvantagens

O PR é uma forma transparente de manter a colaboração de código do projeto. A funcionalidade conta com referência de issues, marcação de texto, atribuição de responsáveis, visualização de código, comentário de código por linha, comentário geral, entre outras. Bem como a wiki, não existe além dos hiperlinks, uma forma de referenciar a wiki, o que desvincula a motivação desse mapeamento.

### 1.3.3. Exemplos Reais

Muitos projetos utilizam essa funcionalidade, alguns deles:

- [Prezento](https://github.com/mezuro/prezento/pulls)
- [Angular](https://github.com/angular/angular/pulls)
- [Ubuntu](https://github.com/ubuntu/ubuntu-make/pulls)

## 1.4. README

### 1.4.1. Contexto

A intenção de uma _README_ é para rapidamente orientar os leitores sobre o que o seu projeto pode realizar. Ajuda a comunicar as expectativas do projeto e manter contribuidores. Normalmente um _README_ possui as seguintes informações:

* O que o projeto realiza;
* Porque o projeto é útil;
* Como os usuários podem contribuir com o projeto;
* Onde os usuários podem buscar ajuda para com o seu projeto;
* Quem mantém e contribui com o projeto;

# 2. Github - Extensões

O Github permite que você crie ou configure integrações que interagem com determinados eventos da aplicação. Isso pode ser usado para atualizar uma análise estática, ativar compilações de CI, atualizar uma imagem de backup ou até mesmo implantar em seu servidor de produção. Com esse leque de possibilidades existem extensões adicionáveis ao navegador web e integráveis à plataforma que podem vir a ser uteis no decorrer desse projeto. Abaixo estão listadas algumas da que mais se aproximam da proposta.

## 2.1. [Codecov: Code Coverage Overlay](https://codecov.io)

<a href="https://chrome.google.com/webstore/detail/codecov-extension/keefkhehidemnokodkdkejapdgfjmijf"><img src="https://raw.githubusercontent.com/alrra/browser-logos/master/src/chrome/chrome_48x48.png" width="24" /></a>
<a href="https://addons.mozilla.org/en-US/firefox/addon/codecov-extension/"><img src="https://raw.githubusercontent.com/alrra/browser-logos/master/src/firefox/firefox_48x48.png" width="24" /></a>
<a href="https://addons.opera.com/en/extensions/details/codecov-extension/"><img src="https://raw.githubusercontent.com/alrra/browser-logos/master/src/opera/opera_48x48.png" width="24" /></a>

Cobertura de código para Github e Bitbucket. Suporta commits, blobs, blame, compare, pulls e muito mais. Livre para repositórios de código aberto.

<details><summary>Screenshots</summary>
<img src='https://cloud.githubusercontent.com/assets/2041757/10658044/5a971f60-7893-11e5-8e89-a51cac2b21cf.png'/>
</details>

## 2.2. [GitHub Highlight Selected](https://github.com/Nuclides/github-highlight-selected)

<a href="https://chrome.google.com/webstore/detail/github-highlight-selected/lhiklbgjcblimmjjflobpncgihagcmbj"><img src="https://raw.githubusercontent.com/alrra/browser-logos/master/src/chrome/chrome_48x48.png" width="24" /></a>
<a href="https://github.com/Nuclides/github-highlight-selected/blob/master/README.md"><img src="https://raw.githubusercontent.com/alrra/browser-logos/master/src/safari/safari_48x48.png" width="24" /></a>

Realce a palavra selecionada na exibição da fonte do GitHub como no Sublime.

<details><summary>Screenshots</summary>
 <img src='https://dl.dropboxusercontent.com/s/2un7ezpdipunn70/github-highlight-selected.jpg'>
</details>

## 2.3. [GitHub Pr Filter](https://github.com/danielhusar/github-pr-filter)

<a href="https://chrome.google.com/webstore/detail/github-pr-filter/fjmalelcdgindphooaabcgmmnmoclpee"><img src="https://raw.githubusercontent.com/alrra/browser-logos/master/src/chrome/chrome_48x48.png" width="24" /></a>

Adicionar opção para filtrar arquivos em pull requests.

<details><summary>Screenshots</summary>
 <img src='https://raw.githubusercontent.com/danielhusar/github-pr-filter/master/demo.png'>
</details>

## 2.4. [GitHub Projects Plus](https://github.com/ofzza/github-projects-extension)

<a href="https://chrome.google.com/webstore/detail/github-enterprise-project/gadfbgfecpifebbanedpkjfkoajpkojo"><img src="https://raw.githubusercontent.com/alrra/browser-logos/master/src/chrome/chrome_48x48.png" width="24" /></a>

Oferece ferramentas para github projects

<details><summary>Screenshots</summary>
  <img src='https://lh3.googleusercontent.com/RSLO_y4WLpxuX_FFUYPsCZFzjcuiAhJpGLg-q5AVOj4kMPhhRRh6FSfPl_WpkvCuBuQB-sPq8S8=s640-h400-e365-rw'/>
</details>

## 2.5. [Github Sequence Diagrams](https://bramp.github.io/js-sequence-diagrams/)

<a href="https://chrome.google.com/webstore/detail/zenhub-for-github/ogcgkffhplmphkaahpmffcafajaocjbd"><img src="https://raw.githubusercontent.com/alrra/browser-logos/master/src/chrome/chrome_48x48.png" width="24" /></a>

Permite a criação de diagramas de sequencia  nas paginas do github

<details><summary>Screenshots</summary>
  <img src='https://lh5.googleusercontent.com/a4YlfZekMssrucJC6nBLk6EuL_ltUdC_Evcy1yXJetQ8Bu2aeo8RJ2ZwohGhVyAzmuENZrBJ=s640-h400-e365-rw'/>
</details>

## 2.6. [Github Travis Stat](https://github.com/Yaowenjie/travis-github-chrome-extension)

<a href="https://chrome.google.com/webstore/detail/github-travis-stat/ekkfhiophiaakmeppcnkblpbbjlnlnmh"><img src="https://raw.githubusercontent.com/alrra/browser-logos/master/src/chrome/chrome_48x48.png" width="24" /></a>

This extension is to display travis-ci status for repos in github. There is a visual chart which shows build status and duration changes for recent 10 times.
Extensão para exibir status do travis-ci para repositórios no github. Possui um gráfico visual que mostra status de construção e alterações de duração para 10 vezes recentes.

<details><summary>Screenshots</summary>
  <img src='https://yaowenjie.github.io/images/2016/travis0.png'/>
</details>

## 2.7. [Review on Github](https://github.com/bastilian/ReviewOnGitHub)

<a href="https://chrome.google.com/webstore/detail/review-on-github/eenlonmglmdookfbknbmcgjkpomndjdp"><img src="https://raw.githubusercontent.com/alrra/browser-logos/master/src/chrome/chrome_48x48.png" width="24" /></a>

Reveja os repositórios no GitHub como em um Pull Request. Esta extensão adiciona a capacidade de github.com para fazer anotações em arquivos e adicioná-los como uma lista compilada para uma issue.

## 2.8 [Show All GitHub Issues](https://github.com/sindresorhus/show-all-github-issues)

<a href="https://chrome.google.com/webstore/detail/show-all-github-issues/ahkcgmpcfiijldaijfjekdffckpidieb"><img src="https://raw.githubusercontent.com/alrra/browser-logos/master/src/chrome/chrome_48x48.png" width="24" /></a>
<a href="https://addons.opera.com/en/extensions/details/github-issues-all/"><img src="https://raw.githubusercontent.com/alrra/browser-logos/master/src/opera/opera_48x48.png" width="24" /></a>

Exibe issues e pull requests na guia de issues.

<details><summary>Screenshots</summary>
 <img src='https://raw.githubusercontent.com/sindresorhus/show-all-github-issues/master/screenshot.png'>
</details>

## 2.9. [UMLet GitHub](https://github.com/CalumJEadie/umlet-github)

<a href="https://chrome.google.com/webstore/detail/github-sequence-diagrams/okomebddpkofkggafolekknmhookbkcf"><img src="https://raw.githubusercontent.com/alrra/browser-logos/master/src/chrome/chrome_48x48.png" width="24" /></a>

Exibe diagramas do uml nas pagina do github, diagramas devem ser criados na ferramenta UMLet.

<details><summary>Screenshots</summary>
  <img src='https://raw.githubusercontent.com/CalumJEadie/umlet-github/master/screenshots/view-xml-svg-combined.png'/>
</details>

## 2.10. [Wiki Search for GitHub](https://github.com/linyows/github-wiki-search)

<a href="https://chrome.google.com/webstore/detail/github-wiki-search/gdifdhnjmjaidbajhapmbcbnoocoeooc"><img src="https://raw.githubusercontent.com/alrra/browser-logos/master/src/chrome/chrome_48x48.png" width="24" /></a>

Exibe barra de pesquisa dentre paginas da wki

<details><summary>Screenshots</summary>
  <img src='https://raw.githubusercontent.com/linyows/github-wiki-search/master/images/3.png'/>
</details>

## 2.11. [ZenHub](https://www.zenhub.com/)

<a href="https://chrome.google.com/webstore/detail/zenhub-for-github/ogcgkffhplmphkaahpmffcafajaocjbd"><img src="https://raw.githubusercontent.com/alrra/browser-logos/master/src/chrome/chrome_48x48.png" width="24" /></a>
<a href="https://www.zenhub.com/"><img src="https://raw.githubusercontent.com/alrra/browser-logos/master/src/firefox/firefox_48x48.png" width="24" /></a>

ZenHub é o primeiro conjunto de gerenciamento de projetos que funciona nativamente no GitHub; Aprimorando seu fluxo de trabalho com recursos construídos especificamente para startups, equipes de engenharia de rápida movimentação ea comunidade de código aberto. O produto é uma extensão de navegador que injeta funcionalidades avançadas, incluindo kanban, feedback de colegas por meio de um botão +1 e suporte para carregar qualquer tipo de arquivo diretamente na interface do GitHub. O ZenHub facilita a centralização de todos os processos no GitHub, mantendo sua equipe ágil e ágil.

<details><summary>Screenshots</summary>
  <img src='https://dl.dropboxusercontent.com/s/yosmyg8zsl5tyc5/zenhub.jpg'/>
</details>
