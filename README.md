# Projeto de Automação de Testes Web com Cypress

Este projeto é um exemplo simples de automação de testes web utilizando o Cypress, sem uso de Page Objects ou comandos customizados. A estrutura foi criada para facilitar o início rápido de testes end-to-end.

## Estrutura do Projeto

```
qadofuturo/
├── cypress/
│   ├── e2e/
│   │   └── login.cy.js
│   └── support/
│       └── index.js
├── cypress.config.js
├── package.json
└── README.md
```


## Sobre os testes

O arquivo `cypress/e2e/login.cy.js` contém cenários de login:
- Login com sucesso
- Login com e-mail vazio

Os seletores foram adaptados para cobrir os padrões mais comuns. Ajuste conforme o HTML real da sua aplicação.

## Requisitos
- Node.js
- npm

## Referências
- [Cypress Documentation](https://docs.cypress.io/)

---

Qualquer dúvida ou sugestão, fique à vontade para abrir uma issue ou contribuir!
