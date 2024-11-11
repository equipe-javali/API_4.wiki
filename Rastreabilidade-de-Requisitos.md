## Índice

1. [Introdução](#introdução)
2. [Visão Geral do Projeto](#visão-geral-do-projeto)
3. [Requisitos](#requisitos)
   - [Requisitos Funcionais](#requisitos-funcionais)
   - [Requisitos Não Funcionais](#requisitos-não-funcionais)
4. [Backlog de User Stories](#backlog-do-produto)
5. [Critérios de Aceitação](#critérios-de-aceitação)
6. [Definição de Pronto (DoD)](#definição-de-pronto-dod)
7. [Definição de Feito (DoR)](#definição-de-feito-dor)
8. [Rastreabilidade de Requisitos](#rastreabilidade-de-requisitos)
9. [Conclusão](#conclusão)

---

## Introdução

Este documento apresenta a organização da documentação do projeto para a rastreabilidade de requisitos. A estrutura permite rastrear os requisitos desde a fase inicial até o desenvolvimento e a entrega, garantindo que cada funcionalidade atenda a um ou mais requisitos funcionais ou não funcionais.

## Visão Geral do Projeto

O objetivo do projeto é desenvolver um sistema onde os dados coletados pelos sensores de direção e velocidade do vento, índice pluviométrico, umidade, temperatura e pressão devem ser recepcionados, tratados e exibidos em um portal capaz de disponibilizar relatórios, dashboards e demonstrar os conceitos matemáticos envolvidos nos cálculos dos parâmetros, bem como relacionar a importância do monitoramento ambiental como ferramenta para evitar desastres naturais através da geração de alertas.

## Requisitos

### Requisitos Funcionais

Os requisitos funcionais representam as funcionalidades que o sistema deve ter para atender às necessidades do usuário. Cada requisito funcional está ligado a uma ou mais **User Stories** no backlog do projeto.

[Requisitos Funcionais](https://github.com/equipe-javali/API_4?tab=readme-ov-file#clipboard-requisitos-funcionais)

### Requisitos Não Funcionais

Os requisitos não funcionais definem como o sistema deve se comportar em termos de desempenho, segurança, usabilidade, etc.

[Requisitos Não Funcionais](https://github.com/equipe-javali/API_4?tab=readme-ov-file#clipboard-requisitos-n%C3%A3o-funcionais)

### Épicos
Cada User Story possui o requisito funcional ou não funcional a qual está relacionada.

[Épicos](https://github.com/equipe-javali/API_4?tab=readme-ov-file#%C3%A9picos)

### Critérios de Aceitação

Os critérios de aceitação estão vinculados às User Stories correspondentes.

[Critérios de Aceitação](https://github.com/equipe-javali/API_4?tab=readme-ov-file#backlog-total)

## Backlog do Produto

As **User Stories** são criadas a partir dos requisitos funcionais e não funcionais. Cada história está ligada a um requisito e possui critérios de aceitação para garantir que a funcionalidade seja entregue corretamente.

[Backlog Total](https://github.com/equipe-javali/API_4?tab=readme-ov-file#backlog-total)

## Definição de Pronto (DoD)

A **Definição de Pronto (DoD)** é a lista de atividades que uma funcionalidade precisa passar para ser considerada completa e pronta para ser lançada.

[DoD](https://github.com/equipe-javali/API_4/wiki/Planejamento#dod)

## Definição de Feito (DoR)

A **Definição de Feito (DoR)** garante que uma user story tem todos os detalhes necessários antes de começar a ser desenvolvida.

[DoR](https://github.com/equipe-javali/API_4/wiki/Planejamento#dor)

## Sprint

Cada Sprint possui sua própria branch, com seu objetivo, os requisitos funcionais e não funcionais que atende (Épicos), o backlog, DoR e DoD, e o MVP.

- [Sprint 1](https://github.com/equipe-javali/API_4/tree/sprint1)
- [Sprint 2](https://github.com/equipe-javali/API_4/tree/sprint2)
- [Sprint 3](https://github.com/equipe-javali/API_4/tree/sprint3)

## Padrão de Branch

A descrição da branch refere-se a uma tarefa ou conjunto de tarefas.

[Descrição da Branch](https://github.com/equipe-javali/API_4_FRONT/tree/73ef5f94f66555450b582611c55f332468561a88?tab=readme-ov-file#descrição-das-branches)

## Padrão de Commit

Os commits descrevem o que foi feito e qual tarefa atendem.

[Padrão de Commit](https://github.com/equipe-javali/API_4_FRONT/tree/73ef5f94f66555450b582611c55f332468561a88?tab=readme-ov-file#padrão-de-commit)

## Tasks

Para o gerenciamento das Tasks foi utilizado o modelo Scrum através da plataforma Taiga. Cada Task possui o seu ID e a User Story correspondente. 

![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/b0890e44-3f4e-41b4-90df-936c499fb81e/d604ddcb-2586-4fe4-ac53-7d9d566dd893/image.png)

## Rastreabilidade de Requisitos

A ligação entre requisitos, user stories, critérios de aceitação e status de desenvolvimento é mostrada na seguinte tabela. Portanto esta organização serve para garantir que cada requisito é rastreável até sua implementação final.

| Requisito | User Story | Task    | Branch Sprint | Branch Task | Commit ID                 | Status    |
| --------- | ---------- | ------- | ------------- | ----------- | ------------------------- | --------- |
| RF01      | US01       | Task-01 | Sprint 1      | Task-01     | Descrição do commit-TG 01  | Completo  |

## Conclusão

A documentação apresentada tem como objetivo fornecer uma visão clara e rastreável dos requisitos do projeto, garantindo que as funcionalidades sejam desenvolvidas de acordo com as expectativas dos usuários. Cada requisito pode ser rastreado, garantindo que o projeto mantenha um alto nível de controle e organização.
