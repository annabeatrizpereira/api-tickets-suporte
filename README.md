# Ticket Suporte ✨

Projeto desenvolvido durante os estudos de **Node.js** e **JavaScript**, com foco no desenvolvimento de uma API para gerenciamento e controle de chamados de suporte (tickets).

## 📌 Descrição

O **Ticket Suporte** é uma API desenvolvida em Node.js puro/JavaScript que permite gerenciar o ciclo de vida de chamados de suporte.

A aplicação conta com persistência de dados em arquivo local JSON, manipuladores de rotas e middlewares customizados, permitindo a criação, listagem, atualização, alteração de status e remoção de tickets de forma simples e eficiente.

## 🚀 Tecnologias

<p>
  <img src="https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white" alt="Node.js" />
  <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=000" alt="JavaScript" />
  <img src="https://img.shields.io/badge/JSON-000000?style=for-the-badge&logo=json&logoColor=white" alt="JSON" />
</p>

## 💻 Projeto

Entre as principais funcionalidades do projeto estão:

- **Criação de Tickets**: Registro de novos chamados de suporte (`create.js`).
- **Listagem de Tickets**: Consulta de chamados com suporte a parâmetros de busca/filtros (`index.js` e `extractQueryParams`).
- **Atualização de Tickets**: Edição dos dados de um chamado existente (`update.js`).
- **Atualização de Status**: Alteração do estado/status do chamado (`updateStatus.js`).
- **Remoção de Tickets**: Exclusão de chamados do sistema (`remove.js`).
- **Persistência de Dados**: Banco de dados leve baseado em arquivo `db.json`.
- **Middlewares Customizados**: Tratam requisições e respostas JSON, além de realizar o roteamento dinâmico e o parsing de URLs (`jsonHandler.js` e `parseRoutePath.js`).

---

<small>Thank you for reading! ❤️</small>
