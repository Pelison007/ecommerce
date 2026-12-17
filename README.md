<h1 align="center">🛒 Ecommerce</h1>

<p align="center">
  Projeto acadêmico Full Stack de gerenciamento de produtos.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/.NET-8-512BD4?style=for-the-badge&logo=dotnet" />
  <img src="https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react" />
  <img src="https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript" />
  <img src="https://img.shields.io/badge/SQLite-003B57?style=for-the-badge&logo=sqlite" />
  <img src="https://img.shields.io/badge/Status-Prot%C3%B3tipo-orange?style=for-the-badge" />
</p>

## 📖 Sobre o projeto

Projeto acadêmico desenvolvido durante a disciplina de Desenvolvimento de Software Visual, no curso de Ciência da Computação.

O objetivo é praticar o desenvolvimento Full Stack, integrando uma API REST desenvolvida em ASP.NET Core a uma interface web utilizando React e TypeScript.

## ⚙️ Funcionalidades

### Backend

- Cadastro de produtos.
- Listagem de produtos.
- Busca de produtos pelo nome.
- Alteração de produtos.
- Remoção de produtos.
- Persistência de dados com SQLite.
- Validação básica de dados.

### Frontend

- Componente de cadastro de produtos em implementação.
- Componente de listagem de produtos.
- Comunicação com a API utilizando Fetch.
- Gerenciamento de estados com React Hooks.

## 🛠️ Tecnologias utilizadas

### Backend

- C#
- ASP.NET Core (.NET 8)
- Minimal API
- Entity Framework Core 8
- SQLite

### Frontend

- React
- TypeScript
- Create React App
- Fetch API

## 📂 Estrutura do projeto

| Pasta ou arquivo | Descrição |
|---|---|
| `API/Data` | Contexto do banco de dados |
| `API/Models` | Modelos da aplicação |
| `API/Migrations` | Migrações do banco de dados |
| `API/Tests` | Requisições HTTP para testes |
| `API/Program.cs` | Configuração e endpoints da API |
| `front/src` | Código-fonte do frontend |
| `Ecommerce.sln` | Solução do projeto .NET |

## 🔗 Endpoints da API

| Método | Endpoint | Descrição |
|---|---|---|
| GET | `/api/produto/listar` | Listar produtos |
| POST | `/api/produto/cadastrar` | Cadastrar produto |
| GET | `/api/produto/buscar/{nome}` | Buscar produto |
| PUT | `/api/produto/alterar/{id}` | Alterar produto |
| DELETE | `/api/produto/remover/{id}` | Remover produto |

## 🚀 Como executar

### Pré-requisitos

- SDK do .NET 8
- Ferramenta dotnet-ef compatível com EF Core 8
- Node.js
- npm

### Backend

Na pasta `API`, execute:

```bash
dotnet restore
dotnet ef database update
dotnet run --launch-profile http
```

Endereço da API: `http://localhost:5195`

### Frontend

Em outro terminal, acesse a pasta `front` e execute:

```bash
npm ci
npm start<h1 align="center">🛒 Ecommerce</h1>

<p align="center">
  Projeto acadêmico Full Stack de gerenciamento de produtos.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/.NET-8-512BD4?style=for-the-badge&logo=dotnet" />
  <img src="https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react" />
  <img src="https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript" />
  <img src="https://img.shields.io/badge/SQLite-003B57?style=for-the-badge&logo=sqlite" />
  <img src="https://img.shields.io/badge/Status-Prot%C3%B3tipo-orange?style=for-the-badge" />
</p>

## 📖 Sobre o projeto

Projeto acadêmico desenvolvido durante a disciplina de Desenvolvimento de Software Visual, no curso de Ciência da Computação.

O objetivo é praticar o desenvolvimento Full Stack, integrando uma API REST desenvolvida em ASP.NET Core a uma interface web utilizando React e TypeScript.

## ⚙️ Funcionalidades

### Backend

- Cadastro de produtos.
- Listagem de produtos.
- Busca de produtos pelo nome.
- Alteração de produtos.
- Remoção de produtos.
- Persistência de dados com SQLite.
- Validação básica de dados.

### Frontend

- Componente de cadastro de produtos em implementação.
- Componente de listagem de produtos.
- Comunicação com a API utilizando Fetch.
- Gerenciamento de estados com React Hooks.

## 🛠️ Tecnologias utilizadas

### Backend

- C#
- ASP.NET Core (.NET 8)
- Minimal API
- Entity Framework Core 8
- SQLite

### Frontend

- React
- TypeScript
- Create React App
- Fetch API

## 📂 Estrutura do projeto

| Pasta ou arquivo | Descrição |
|---|---|
| `API/Data` | Contexto do banco de dados |
| `API/Models` | Modelos da aplicação |
| `API/Migrations` | Migrações do banco de dados |
| `API/Tests` | Requisições HTTP para testes |
| `API/Program.cs` | Configuração e endpoints da API |
| `front/src` | Código-fonte do frontend |
| `Ecommerce.sln` | Solução do projeto .NET |

## 🔗 Endpoints da API

| Método | Endpoint | Descrição |
|---|---|---|
| GET | `/api/produto/listar` | Listar produtos |
| POST | `/api/produto/cadastrar` | Cadastrar produto |
| GET | `/api/produto/buscar/{nome}` | Buscar produto |
| PUT | `/api/produto/alterar/{id}` | Alterar produto |
| DELETE | `/api/produto/remover/{id}` | Remover produto |

## 🚀 Como executar

### Pré-requisitos

- SDK do .NET 8
- Ferramenta dotnet-ef compatível com EF Core 8
- Node.js
- npm

### Backend

Na pasta `API`, execute:

```bash
dotnet restore
dotnet ef database update
dotnet run --launch-profile http
```

Endereço da API: `http://localhost:5195`

### Frontend

Em outro terminal, acesse a pasta `front` e execute:

```bash
npm ci
npm start
```

## 📚 Aprendizados

- Desenvolvimento de APIs REST.
- Operações CRUD.
- Injeção de dependências.
- Persistência de dados.
- Migrações com Entity Framework Core.
- Integração entre frontend e backend.
- Requisições HTTP.
- Gerenciamento de estados com React.

## 📌 Estado do projeto

Protótipo acadêmico com CRUD de produtos implementado no backend e integração parcial com o frontend.

Não representa uma plataforma de comércio eletrônico completa ou preparada para produção.

O código original das atividades acadêmicas foi preservado como registro de aprendizado.
```

## 📚 Aprendizados

- Desenvolvimento de APIs REST.
- Operações CRUD.
- Injeção de dependências.
- Persistência de dados.
- Migrações com Entity Framework Core.
- Integração entre frontend e backend.
- Requisições HTTP.
- Gerenciamento de estados com React.

## 📌 Estado do projeto

Protótipo acadêmico com CRUD de produtos implementado no backend e integração parcial com o frontend.

Não representa uma plataforma de comércio eletrônico completa ou preparada para produção.

O código original das atividades acadêmicas foi preservado como registro de aprendizado.
