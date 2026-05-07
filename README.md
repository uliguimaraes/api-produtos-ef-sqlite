# 📦 API de Gerenciamento de Produtos

Esta é uma Web API minimalista construída com **.NET 10** (ou a versão que estás a usar) durante a aula de desenvolvimento de sistemas. O projeto demonstra um **CRUD completo** (Create, Read, Update, Delete) utilizando o **Entity Framework Core** e base de dados **SQLite**.

## 🚀 Tecnologias Utilizadas

* **C#** com **.NET 10**
* **Minimal APIs**: Para uma estrutura de rotas leve e moderna.
* **Entity Framework Core**: Como ORM para mapeamento objeto-relacional.
* **SQLite**: Base de dados local em ficheiro, facilitando a portabilidade.
* **Swagger (OpenAPI)**: Para documentação e teste das rotas.

## 🛠️ Funcionalidades

A API permite realizar as seguintes operações:

- [x] **Listar todos os produtos**: `GET /produtos`
- [x] **Obter produto por ID**: `GET /produtos/{id}`
- [x] **Criar um novo produto**: `POST /produtos`
- [x] **Atualizar um produto existente**: `PUT /produtos/{id}`
- [x] **Remover um produto**: `DELETE /produtos/{id}`
- [x] **Verificar status da API**: `GET /status`

## 📁 Estrutura do Código

- **Modelo (`Produto`)**: Representa a tabela de produtos com propriedades como Id, Nome, Preço e Status (Ativo).
- **Contexto (`AppDbContext`)**: Gere a conexão com o SQLite e o mapeamento da entidade.
- **Configuração Automática**: O projeto utiliza `db.Database.EnsureCreated()`, o que significa que a base de dados SQLite é criada automaticamente ao iniciar a aplicação.

## ⚙️ Como Executar o Projeto

1. **Clonar o repositório:**
   ```bash
   git clone [https://github.com/TEU_USUARIO/NOME_DO_REPO.git](https://github.com/TEU_USUARIO/NOME_DO_REPO.git)
