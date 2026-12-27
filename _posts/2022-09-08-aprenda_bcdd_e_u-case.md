---
title: "Conteúdos para aprender sobre B/CDD, casos de uso, gem u-case"
last_modified_at: 2022-09-08T14:48:00-03:00
categories:
  - Blog
tags:
  - ruby
  - rails
  - bcdd
  - u-case
---

Este texto é de 2022. O que existe hoje sobre B/CDD está em [bcdd.dev](https://bcdd.dev/br/), e as minhas palestras estão em [rodrigoserradura.com](https://rodrigoserradura.com/br/palestras/).
{: .notice--info}

- [B/CDD](#bcdd)
  - [Palestra: Business/Context Driven Development](#palestra-businesscontext-driven-development)
  - [Introducing B/CDD](#introducing-bcdd)
  - [Artigo no LinkedIn - Pedro Basilio de Camargo Neto](#artigo-no-linkedin---pedro-basilio-de-camargo-neto)
  - [Hierarquia de necessidades do software - Otavio Lemos](#hierarquia-de-necessidades-do-software---otavio-lemos)
  - [Palestra: De service objects a use cases](#palestra-de-service-objects-a-use-cases)
- [Gem u-case / Casos de uso](#gem-u-case--casos-de-uso)
  - [Palestra: Entenda na prática o poder do railway oriented programming](#palestra-entenda-na-prática-o-poder-do-railway-oriented-programming)
  - [Live coding: Refatorando um app Rails legado com casos de uso + SOLID na prática](#live-coding-refatorando-um-app-rails-legado-com-casos-de-uso--solid-na-prática)
- [Extra](#extra)
  - [Palestra: Métodos que potencializam equipes de desenvolvimento de software](#palestra-métodos-que-potencializam-equipes-de-desenvolvimento-de-software)

## B/CDD

### Palestra: Business/Context Driven Development

<iframe width="560" height="315" src="https://www.youtube.com/embed/C6vCOh0rKVI" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture" allowfullscreen></iframe>

<br />

**Links relacionado:**

* <a href="https://speakerdeck.com/serradura/cdd-business-context-driven-development-with-ruby-on-rails" target="_blank">Slides da palestra</a>
* <a href="https://github.com/serradura/todo-bcdd" target="_blank">https://github.com/serradura/todo-bcdd</a>

### Introducing B/CDD

Esse <a href="/pt-BR/blog/introducing-bcdd/" target="_blank">link</a> é o único conteúdo em inglês dessa lista, o mesmo apresenta digramas e descreve o processo tanto no fluxo de desenvolvimento quanto no código.

### Artigo no LinkedIn - Pedro Basilio de Camargo Neto

Esse <a href="https://www.linkedin.com/posts/pedro-basilio_caso-t%C3%ADpico-uma-empresa-novata-com-pouca-activity-6956772219867807744-MlF9/?utm_source=share&utm_medium=member_desktop" target="_blank">artigo</a> incrível descreve com maestria os problemas de não equilibrar qualidade e velocidade desde o início do desenvolvimento e aborda como o B/CDD visa resolver isso.

**PS:** A repercussão foi tamanha que <a href="https://www.linkedin.com/news/story/os-riscos-de-programar-no-m%C3%A9todo-vai-cavalo-4913825/" target="_blank">virou destaque no LinkedIn</a>.

### Hierarquia de necessidades do software - Otavio Lemos

Nesse vídeo o Otavio Lemos faz uma analogia com a hierarquia de necessidades humanas de Maslow, aplicada as necessidades do software e indica a palestra do B/CDD no final.

Esse conteúdo é extremamente válido já que destaca os diferentes níveis de maturidade em práticas de engenharia de software que uma aplicação/time deveria almejar.

<iframe width="560" height="315" src="https://www.youtube.com/embed/0F4fIU-D5ig" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture" allowfullscreen></iframe>

### Palestra: De service objects a use cases

Nessa palestra, apresento diferentes formas de organizar uma aplicação Ruby on Rails.

A palestra do B/CDD é a sucessora dessa, então assistir esse conteúdo te ajudará entender porque o B/CDD é uma alternativa melhor ao Rails Way (com ou sem service objects).

<iframe width="560" height="315" src="https://www.youtube.com/embed/ySNzVfmYy5g" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture" allowfullscreen></iframe>

<br />

**Links relacionado:**

* <a href="https://github.com/serradura/from-fat-controllers-to-use-cases" target="_blank">https://github.com/serradura/from-fat-controllers-to-use-cases</a>

## Gem u-case / Casos de uso

### Palestra: Entenda na prática o poder do railway oriented programming

Conto a história por detrás da gem e ensino os diferentes recursos (do básico ao avançado) que a mesma oferece para escrever casos de uso/processos como código.

<iframe width="560" height="315" src="https://www.youtube.com/embed/rtyZ8K58MbU?start=6429" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture" allowfullscreen></iframe>

<br/>

**Links relacionados:**

* <a href="https://speakerdeck.com/serradura/u-case-casos-de-uso-em-ruby-entenda-na-pratica-o-poder-do-railway-oriented-programming-rodrigo-serradura" target="_blank">Slides da palestra</a>
* <a href="https://serradura.github.io/pt-BR/blog/introducao-gem-u-case/" target="_blank">Introdução a gem u-case</a> (escrito muito antes da gravação desse vídeo).

### Live coding: Refatorando um app Rails legado com casos de uso + SOLID na prática

<iframe width="560" height="315" src="https://www.youtube.com/embed/VxQj-8lx24s?start=4096s" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture" allowfullscreen></iframe>

<br/>

**Links relacionado:**

* <a href="https://github.com/serradura/rails_app_to_refactor" target="_blank">https://github.com/serradura/rails_app_to_refactor</a>

## Extra

### Palestra: Métodos que potencializam equipes de desenvolvimento de software

Nessa palestra apresento de forma prática o método Kanban e outras práticas que podem / devem ser usados em conjunto com o B/CDD.

<iframe width="560" height="315" src="https://www.youtube.com/embed/HiOhgO2loKQ" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture" allowfullscreen></iframe>

<br/>

**Links relacionado:**

* <a href="https://speakerdeck.com/serradura/entender-para-atender-metodos-que-potencializam-equipes-de-desenvolvimento-de-software" target="_blank">Slides da palestra</a>

---

Já ouviu falar do **ada.rb - Arquitetura e Design de Aplicações em Ruby**? É um grupo focado em práticas de engenharia de software com Ruby. Acesse o <a href="https://t.me/ruby_arch_design_br" target="_blank">canal no telegram</a> e junte-se a nós em nosso <a href="https://meetup.com/pt-BR/arquitetura-e-design-de-aplicacoes-ruby/" target="_blank">meetup mensal</a> (100% on-line).
