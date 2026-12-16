# Casos de teste manuais

**Sistema:** Practice Software Testing (Toolshop) — https://practicesoftwaretesting.com
**Escopo:** cadastro, login, busca e carrinho
**Ambiente:** Chrome (versão atual), desktop
**Legenda de status:** Não executado | Passou | Falhou

> Atualize a coluna **Status** e anexe prints em `manual/evidencias/` conforme for executando.

## Resumo

| ID | Funcionalidade | Cenário | Tipo | Prioridade | Status |
|---|---|---|---|---|---|
| CT01 | Cadastro | Cadastro com dados válidos | Positivo | Alta | Não executado |
| CT02 | Cadastro | Cadastro com e-mail já existente | Negativo | Alta | Não executado |
| CT03 | Cadastro | Cadastro com campos obrigatórios vazios | Negativo | Média | Não executado |
| CT04 | Login | Login com credenciais válidas | Positivo | Alta | Não executado |
| CT05 | Login | Login com senha incorreta | Negativo | Alta | Não executado |
| CT06 | Login | Login com e-mail não cadastrado | Negativo | Média | Não executado |
| CT07 | Busca | Buscar produto pelo nome | Positivo | Média | Não executado |
| CT08 | Carrinho | Adicionar produto ao carrinho | Positivo | Alta | Não executado |
| CT09 | Carrinho | Remover produto do carrinho | Positivo | Média | Não executado |
| CT10 | Carrinho | Alterar quantidade de um produto no carrinho | Positivo | Média | Não executado |

## Dados de teste

| Dado | Valor |
|---|---|
| Usuário existente | `customer@practicesoftwaretesting.com` |
| Senha do usuário existente | `welcome01` |
| E-mail novo (cadastro) | Use um e-mail único a cada execução, ex.: `gustavo.qa+0001@exemplo.com` |
| Produto para busca | Um produto qualquer exibido na home (anote o nome usado) |

---

## CT01 — Cadastro com dados válidos

- **Prioridade:** Alta
- **Pré-condição:** Não estar logado. Ter um e-mail que ainda não foi cadastrado.
- **Passos:**
  1. Acessar a página inicial.
  2. Clicar em **Sign in** e depois em **Register your account**.
  3. Preencher todos os campos obrigatórios com dados válidos e um e-mail novo.
  4. Clicar em **Register**.
- **Resultado esperado:** Conta criada com sucesso e usuário direcionado para a tela de login.
- **Resultado obtido:** _preencher na execução_
- **Status:** Não executado

## CT02 — Cadastro com e-mail já existente

- **Prioridade:** Alta
- **Pré-condição:** Existir um usuário cadastrado com o e-mail `customer@practicesoftwaretesting.com`.
- **Passos:**
  1. Acessar a tela de cadastro.
  2. Preencher todos os campos com dados válidos, usando o e-mail `customer@practicesoftwaretesting.com`.
  3. Clicar em **Register**.
- **Resultado esperado:** O sistema não cria a conta e exibe mensagem informando que o e-mail já está em uso.
- **Resultado obtido:** _preencher na execução_
- **Status:** Não executado

## CT03 — Cadastro com campos obrigatórios vazios

- **Prioridade:** Média
- **Pré-condição:** Não estar logado.
- **Passos:**
  1. Acessar a tela de cadastro.
  2. Deixar todos os campos em branco.
  3. Clicar em **Register**.
- **Resultado esperado:** O cadastro não é enviado e cada campo obrigatório exibe mensagem de validação.
- **Resultado obtido:** _preencher na execução_
- **Status:** Não executado

## CT04 — Login com credenciais válidas

- **Prioridade:** Alta
- **Pré-condição:** Usuário `customer@practicesoftwaretesting.com` existente. Não estar logado.
- **Passos:**
  1. Acessar a tela de login (**Sign in**).
  2. Informar e-mail `customer@practicesoftwaretesting.com` e senha `welcome01`.
  3. Clicar em **Login**.
- **Resultado esperado:** Login realizado e usuário direcionado para a área da conta, com o nome exibido no menu.
- **Resultado obtido:** _preencher na execução_
- **Status:** Não executado

## CT05 — Login com senha incorreta

- **Prioridade:** Alta
- **Pré-condição:** Usuário `customer@practicesoftwaretesting.com` existente. Não estar logado.
- **Passos:**
  1. Acessar a tela de login.
  2. Informar o e-mail `customer@practicesoftwaretesting.com` e uma senha errada (ex.: `senhaErrada123`).
  3. Clicar em **Login**.
- **Resultado esperado:** O login é recusado e é exibida mensagem de credenciais inválidas. O usuário continua na tela de login.
- **Resultado obtido:** _preencher na execução_
- **Status:** Não executado

## CT06 — Login com e-mail não cadastrado

- **Prioridade:** Média
- **Pré-condição:** Não estar logado.
- **Passos:**
  1. Acessar a tela de login.
  2. Informar um e-mail que não existe (ex.: `naoexiste@exemplo.com`) e qualquer senha.
  3. Clicar em **Login**.
- **Resultado esperado:** O login é recusado e é exibida mensagem de credenciais inválidas.
- **Resultado obtido:** _preencher na execução_
- **Status:** Não executado

## CT07 — Buscar produto pelo nome

- **Prioridade:** Média
- **Pré-condição:** Estar na página inicial.
- **Passos:**
  1. Digitar no campo de busca o nome (ou parte do nome) de um produto visível na home.
  2. Clicar em **Search**.
- **Resultado esperado:** A lista exibe apenas produtos relacionados ao termo pesquisado, incluindo o produto buscado.
- **Resultado obtido:** _preencher na execução_
- **Status:** Não executado

## CT08 — Adicionar produto ao carrinho

- **Prioridade:** Alta
- **Pré-condição:** Carrinho vazio.
- **Passos:**
  1. Na página inicial, clicar em um produto.
  2. Na página do produto, clicar em **Add to cart**.
  3. Abrir o carrinho pelo ícone no topo da página.
- **Resultado esperado:** O produto aparece no carrinho com quantidade 1, preço unitário e total corretos.
- **Resultado obtido:** _preencher na execução_
- **Status:** Não executado

## CT09 — Remover produto do carrinho

- **Prioridade:** Média
- **Pré-condição:** Ter pelo menos um produto no carrinho (executar CT08).
- **Passos:**
  1. Abrir o carrinho.
  2. Clicar no botão de remover do produto.
- **Resultado esperado:** O produto é removido e o carrinho passa a exibir que está vazio, com total atualizado.
- **Resultado obtido:** _preencher na execução_
- **Status:** Não executado

## CT10 — Alterar quantidade de um produto no carrinho

- **Prioridade:** Média
- **Pré-condição:** Ter um produto no carrinho (executar CT08).
- **Passos:**
  1. Abrir o carrinho.
  2. Alterar a quantidade do produto para 3.
- **Resultado esperado:** O total da linha e o total geral são recalculados corretamente (preço unitário × 3).
- **Resultado obtido:** _preencher na execução_
- **Status:** Não executado
