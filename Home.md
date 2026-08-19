# TaskFlow

## Visão geral

TaskFlow é uma aplicação web para gerenciamento pessoal de tarefas.

A ideia central é simples: o usuário possui uma conta e pode criar suas próprias tarefas, acompanhar o que precisa ser feito e marcar as tarefas como concluídas.

O projeto será desenvolvido inicialmente como um **MVP**, mantendo o escopo pequeno e funcional. Novas funcionalidades poderão ser adicionadas posteriormente conforme a evolução do projeto.

## Objetivo

Desenvolver uma aplicação full-stack que permita ao usuário:

* Criar uma conta;
* Fazer login;
* Criar tarefas;
* Visualizar suas tarefas;
* Editar tarefas;
* Excluir tarefas;
* Marcar tarefas como concluídas;
* Criar tags;
* Associar tags às tarefas.

Além de desenvolver a aplicação, o projeto será utilizado para praticar conceitos de desenvolvimento de software, incluindo **TDD, arquitetura em camadas, APIs REST, persistência de dados e containerização**.

## Tecnologias

### Front-end

* React
* JavaScript/TypeScript
* Vite

### Back-end

* Java 25
* Spring Boot
* Spring Web
* Spring Data JPA
* Maven

### Banco de dados

* PostgreSQL

### Infraestrutura

* Docker
* Docker Compose

## Arquitetura

O TaskFlow será dividido em três componentes principais:

```text
┌─────────────────────┐
│       React         │
│      Front-end      │
└──────────┬──────────┘
           │ HTTP/REST
           ▼
┌─────────────────────┐
│     Spring Boot     │
│       Back-end      │
└──────────┬──────────┘
           │ JDBC/JPA
           ▼
┌─────────────────────┐
│     PostgreSQL      │
│      Database       │
└─────────────────────┘
```

Durante o desenvolvimento, esses componentes poderão inicialmente ser executados de forma independente. Posteriormente, a aplicação será executada utilizando Docker Compose.

## MVP

O MVP será composto pelas seguintes funcionalidades:

### Usuários

* Cadastro de usuário;
* Login;
* Cada usuário possui suas próprias tarefas e tags.

### Tarefas

* Criar tarefa;
* Listar tarefas;
* Visualizar tarefa;
* Editar tarefa;
* Excluir tarefa;
* Marcar tarefa como concluída;
* Desmarcar tarefa como concluída.

### Tags

* Criar tag;
* Editar tag;
* Excluir tag;
* Associar tag a uma tarefa;
* Remover tag de uma tarefa.

## Desenvolvimento

O desenvolvimento seguirá uma abordagem incremental.

Sempre que possível, novas funcionalidades serão implementadas utilizando **Test-Driven Development (TDD)**:

```text
Red
  ↓
Escrever um teste que falha
  ↓
Green
  ↓
Implementar o suficiente para o teste passar
  ↓
Refactor
  ↓
Melhorar a implementação mantendo os testes passando
```

As funcionalidades serão divididas em pequenas unidades de trabalho através das Issues do repositório.

## Futuras funcionalidades

Funcionalidades que não fazem parte do MVP poderão ser adicionadas posteriormente, como:

* Prioridades;
* Datas de vencimento;
* Filtros;
* Pesquisa;
* Ordenação;
* Tarefas recorrentes;
* Compartilhamento de tarefas;
* Notificações;
* Dashboard;
* Outras funcionalidades definidas durante o desenvolvimento.

Essas funcionalidades não fazem parte do escopo inicial e serão avaliadas conforme a evolução do projeto.
