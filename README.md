# Toolshop QA Portfolio

Portfólio de QA com **testes manuais**, **testes de API** e **testes automatizados com Playwright**, aplicados em um e-commerce de práticas: o [Practice Software Testing (Toolshop)](https://practicesoftwaretesting.com).

> Projeto de estudo. O objetivo é mostrar, de forma simples e organizada, como eu planejo, executo e automatiza testes.

## Sistema testado

| Item | Link |
|---|---|
| Aplicação web | https://practicesoftwaretesting.com |
| API | https://api.practicesoftwaretesting.com |
| Documentação da API (Swagger) | https://api.practicesoftwaretesting.com/api/documentation |
| Versão com bugs (para exploração) | https://with-bugs.practicesoftwaretesting.com |

## Escopo

| Frente | Quantidade | Pasta | Status |
|---|---|---|---|
| Testes manuais | 10 casos de teste + relatórios de bug | [`manual/`](manual/) | Casos escritos, execução em andamento |
| Testes de API | 6 testes | [`api/`](api/) | Em breve |
| Automação E2E (Playwright) | 5 testes | [`e2e/`](e2e/) | Em breve |

**Funcionalidades cobertas:** cadastro, login, busca de produtos e carrinho.

**Fora do escopo:** checkout com pagamento, área administrativa, performance, segurança e testes em múltiplos navegadores.

## Tecnologias

- Playwright + TypeScript (E2E e API)
- Page Object Model
- GitHub Actions (CI)
- Markdown para a documentação dos testes manuais

## Estrutura do repositório

```
toolshop-qa-portfolio/
├── manual/          casos de teste e relatórios de bug
├── api/             testes de API
├── e2e/             testes Playwright (com pages/)
├── .github/workflows/
├── .env.example
└── README.md
```

## Como rodar (será finalizado junto com a automação)

```bash
git clone https://github.com/GustavoCrf14/toolshop-qa-portfolio.git
cd toolshop-qa-portfolio
cp .env.example .env
npm install
npx playwright install --with-deps chromium
npx playwright test
```

## Outros projetos

- [serveRestAPI](https://github.com/GustavoCrf14/serveRestAPI): testes de API com Postman e Newman, com relatório HTML e CI.

## Contato

LinkedIn: https://www.linkedin.com/in/gustavo-souza-7168122a1/
