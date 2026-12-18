# Casos de teste manuais

- **Sistema:** Practice Software Testing (Toolshop) — https://practicesoftwaretesting.com
- **Versão do sistema:** v2.5 (build 2026-12-14), conforme rodapé da aplicação
- **Escopo:** cadastro, login, busca e carrinho
- **Ambiente:** Chrome 158.0.8127.108 (versão oficial, 64 bits), desktop, Windows
- **Legenda de status:** Não executado | Passou | Falhou | Pendente (falta evidência)

> Evidências em `manual/evidencias/`. Este documento usa o site normal como referência. Os defeitos encontrados na versão com bugs estão em [relatorios-de-bug.md](relatorios-de-bug.md).

## Resumo

| ID | Funcionalidade | Cenário | Tipo | Prioridade | Status |
|---|---|---|---|---|---|
| CT01 | Cadastro | Cadastro com dados válidos | Positivo | Alta | Passou |
| CT02 | Cadastro | Cadastro com e-mail já existente | Negativo | Alta | Passou |
| CT03 | Cadastro | Cadastro com campos obrigatórios vazios | Negativo | Média | Passou |
| CT04 | Login | Login com credenciais válidas | Positivo | Alta | Passou |
| CT05 | Login | Login com senha incorreta | Negativo | Alta | Passou |
| CT06 | Login | Login com e-mail não cadastrado | Negativo | Média | Passou |
| CT07 | Busca | Buscar produto pelo nome | Positivo | Média | Passou |
| CT08 | Carrinho | Adicionar produto ao carrinho | Positivo | Alta | Passou |
| CT09 | Carrinho | Remover produto do carrinho | Positivo | Média | Passou |
| CT10 | Carrinho | Alterar quantidade de um produto no carrinho | Positivo | Média | Passou |

## Dados de teste

| Dado | Valor |
|---|---|
| Usuário cadastrado no CT01 | `pedro.teste@example.com` |
| Senha do usuário | A definida no CT01 (não registrar neste documento) |
| Usuário para CT02 e CT05 | `ana.teste01@example.com` |
| E-mail não cadastrado (CT06) | `jorge.teste@example.com` |
| Regras de senha do formulário | Mínimo de 8 caracteres, maiúscula e minúscula, número e símbolo |
| Atenção com a senha | O site recusa senhas que apareceram em vazamentos de dados. Use uma senha forte e incomum. |
| Telefone e demais dados pessoais | Fictícios |

## Campos do formulário de cadastro

First name, Last name, Date of birth (AAAA-MM-DD), Country (lista), Postal code, House number, Street, City, State, Phone, Email address e Password. O próprio formulário informa que, ao escolher o país e informar o código postal e o número, rua, cidade e estado podem ser preenchidos automaticamente.

---

## CT01 — Cadastro com dados válidos

- **Prioridade:** Alta
- **Pré-condição:** Não estar logado. Ter um e-mail que ainda não foi cadastrado.
- **Passos:**
  1. Acessar https://practicesoftwaretesting.com/auth/register (ou **Sign in** > **Register your account**).
  2. Preencher First name, Last name e Date of birth.
  3. Escolher o país em **Country** e informar Postal code e House number. Preencher Street, City e State caso não sejam preenchidos automaticamente.
  4. Informar Phone e um e-mail novo.
  5. Informar uma senha que atenda às regras exibidas abaixo do campo.
  6. Clicar em **Register**.
- **Resultado esperado:** Conta criada com sucesso e usuário direcionado para a tela de login.
- **Resultado obtido:** A primeira tentativa, com a senha `com uma senha comum, que consta em vazamentos,`, foi recusada com a mensagem de que a senha apareceu em um vazamento de dados e que é preciso escolher outra. Com uma senha diferente, o cadastro foi aceito. A conta foi criada, o que foi confirmado pelo login no CT04.
- **Observação:** O print do redirecionamento para a tela de login logo após o cadastro não foi capturado.
- **Status:** Passou

<details>
<summary>Evidências (4 prints)</summary>

**Formulário de cadastro vazio (topo)**

<img src="evidencias/CT01-01-formulario-vazio-topo.png" width="700" alt="Formulário de cadastro vazio (topo)">

**Formulário vazio: campo de senha e regras**

<img src="evidencias/CT01-02-formulario-vazio-senha-regras.png" width="700" alt="Formulário vazio: campo de senha e regras">

**Dados preenchidos, senha oculta**

<img src="evidencias/CT01-03-dados-preenchidos-senha-oculta.png" width="700" alt="Dados preenchidos, senha oculta">

**Senha recusada por constar em vazamento de dados**

<img src="evidencias/CT01-04-senha-vazada-erro.png" width="700" alt="Senha recusada por constar em vazamento de dados">

</details>

## CT02 — Cadastro com e-mail já existente

- **Prioridade:** Alta
- **Pré-condição:** Existir um usuário cadastrado com o e-mail `ana.teste01@example.com`, criado imediatamente antes do teste.
- **Passos:**
  1. Em uma janela anônima, cadastrar o usuário "Ana Clara" com o e-mail `ana.teste01@example.com` e confirmar que o login funciona.
  2. Sem estar logado, acessar de novo a tela de cadastro.
  3. Preencher todos os campos com dados válidos de outra pessoa ("Bia Lima"), usando o e-mail `ana.teste01@example.com`.
  4. Clicar em **Register**.
- **Resultado esperado:** O sistema não cria a conta e exibe mensagem informando que o e-mail já está em uso.
- **Resultado obtido:** O cadastro foi recusado e a mensagem "A customer with this email address already exists." apareceu abaixo do botão **Register**.
- **Observação:** Em uma execução anterior (conta criada no dia anterior, com duas janelas do mesmo navegador), o cadastro com e-mail repetido pareceu ter sido aceito. Isso não se repetiu no teste controlado e ficou registrado como investigação sem bug confirmado (INV-001 em [relatorios-de-bug.md](relatorios-de-bug.md)).
- **Status:** Passou

<details>
<summary>Evidências (3 prints)</summary>

**Conta da Ana criada (perfil)**

<img src="evidencias/CT02-01-conta-ana-criada.png" width="700" alt="Conta da Ana criada (perfil)">

**Novo cadastro (Bia Lima) com o e-mail da Ana**

<img src="evidencias/CT02-02-cadastro-bia-topo.png" width="700" alt="Novo cadastro (Bia Lima) com o e-mail da Ana">

**Mensagem: e-mail já existe**

<img src="evidencias/CT02-03-erro-email-ja-existe.png" width="700" alt="Mensagem: e-mail já existe">

</details>

## CT03 — Cadastro com campos obrigatórios vazios

- **Prioridade:** Média
- **Pré-condição:** Não estar logado.
- **Passos:**
  1. Acessar a tela de cadastro.
  2. Deixar todos os campos em branco.
  3. Clicar em **Register**.
- **Resultado esperado:** O cadastro não é enviado e cada campo obrigatório exibe mensagem de validação.
- **Resultado obtido:** O cadastro não foi enviado. Todos os campos obrigatórios ficaram com borda vermelha e exibiram mensagem: First name, Last name, Date of Birth (duas mensagens: formato inválido e campo obrigatório), Country, Postcode, House number, Street, City, State, Phone, Email e Password. O campo Password exibiu três mensagens: obrigatória, mínimo de 6 caracteres e "caracteres inválidos".
- **Observação:** A mensagem de senha fala em mínimo de **6** caracteres, mas a lista de regras logo acima do campo exige **8**. Falta confirmar o comportamento real com uma senha de 6 ou 7 caracteres (ver "Pontos a investigar").
- **Status:** Passou

<details>
<summary>Evidências (3 prints)</summary>

**Erros de validação (topo do formulário)**

<img src="evidencias/CT03-01-erros-topo.png" width="700" alt="Erros de validação (topo do formulário)">

**Erros de validação (endereço e telefone)**

<img src="evidencias/CT03-02-erros-meio.png" width="700" alt="Erros de validação (endereço e telefone)">

**Erros de validação (e-mail e senha)**

<img src="evidencias/CT03-03-erros-senha.png" width="700" alt="Erros de validação (e-mail e senha)">

</details>

## CT04 — Login com credenciais válidas

- **Prioridade:** Alta
- **Pré-condição:** Usuário `pedro.teste@example.com` cadastrado (CT01). Não estar logado.
- **Passos:**
  1. Acessar https://practicesoftwaretesting.com/auth/login (**Sign in**).
  2. Informar o e-mail `pedro.teste@example.com` e a senha cadastrada.
  3. Clicar em **Login**.
- **Resultado esperado:** Login realizado e usuário direcionado para a área da conta, com o nome exibido no menu.
- **Resultado obtido:** Login realizado. O usuário foi levado para a página **My account** (`/account`) e o menu superior exibe o nome "Pedro Henrique".
- **Comparação:** Na versão com bugs, o mesmo menu exibe "User Data not found" (BUG-003).
- **Status:** Passou

<details>
<summary>Evidências (3 prints)</summary>

**Tela de login vazia**

<img src="evidencias/CT04-01-tela-login-vazia.png" width="700" alt="Tela de login vazia">

**Login preenchido**

<img src="evidencias/CT04-02-login-preenchido.png" width="700" alt="Login preenchido">

**Página My account após o login**

<img src="evidencias/CT04-03-conta-apos-login.png" width="700" alt="Página My account após o login">

</details>

## CT05 — Login com senha incorreta

- **Prioridade:** Alta
- **Pré-condição:** Usuário cadastrado imediatamente antes do teste (`carla.teste02@example.com`), com login confirmado e sessão encerrada (**Sign out**). Não estar logado.
- **Passos:**
  1. Acessar a tela de login.
  2. Informar o e-mail `carla.teste02@example.com` e uma senha errada.
  3. Clicar em **Login**.
- **Resultado esperado:** O login é recusado e é exibida mensagem de credenciais inválidas. O usuário continua na tela de login.
- **Resultado obtido:** Antes do teste, o login com a senha correta funcionou e levou à página **My account**. Depois do **Sign out**, o login com senha errada foi recusado, o usuário continuou na tela de login e a mensagem "Invalid email or password" apareceu abaixo do botão **Login**.
- **Observação:** A mensagem é a mesma do CT06 (e-mail não cadastrado). Ela não revela se o e-mail existe, o que é uma boa prática de segurança.
- **Status:** Passou

<details>
<summary>Evidências (2 prints)</summary>

**Login com a senha correta (conta existe)**

<img src="evidencias/CT05-01-login-senha-correta.png" width="700" alt="Login com a senha correta (conta existe)">

**Mensagem: Invalid email or password (senha incorreta)**

<img src="evidencias/CT05-02-erro-senha-incorreta.png" width="700" alt="Mensagem: Invalid email or password (senha incorreta)">

</details>

## CT06 — Login com e-mail não cadastrado

- **Prioridade:** Média
- **Pré-condição:** Não estar logado.
- **Passos:**
  1. Acessar a tela de login.
  2. Informar um e-mail que não existe (`jorge.teste@example.com`) e qualquer senha.
  3. Clicar em **Login**.
- **Resultado esperado:** O login é recusado e é exibida mensagem de credenciais inválidas.
- **Resultado obtido:** O login foi recusado e o usuário continuou na tela de login, com a mensagem "Invalid email or password". A mensagem é genérica e não revela se o e-mail existe ou não, o que é uma boa prática de segurança.
- **Status:** Passou

<details>
<summary>Evidências (2 prints)</summary>

**Login com e-mail não cadastrado**

<img src="evidencias/CT06-01-login-preenchido.png" width="700" alt="Login com e-mail não cadastrado">

**Mensagem: Invalid email or password**

<img src="evidencias/CT06-02-erro-credenciais-invalidas.png" width="700" alt="Mensagem: Invalid email or password">

</details>

## CT07 — Buscar produto pelo nome

- **Prioridade:** Média
- **Pré-condição:** Estar na página inicial.
- **Passos:**
  1. Digitar no campo de busca o nome (ou parte do nome) de um produto.
  2. Clicar em **Search**.
- **Resultado esperado:** A lista exibe apenas produtos relacionados ao termo pesquisado, incluindo o produto buscado.

- **Resultado obtido:** Ao buscar "Thor Hammer", a página exibiu "Searched for: Thor Hammer" e "1 product found for 'Thor Hammer'", com o produto Thor Hammer ($11.14).
- **Observação:** O produto buscado não aparecia entre os itens visíveis no print da home. A busca o encontrou mesmo assim.
- **Status:** Passou

<details>
<summary>Evidências (2 prints)</summary>

**Termo digitado no campo de busca**

<img src="evidencias/CT07-01-termo-digitado.png" width="700" alt="Termo digitado no campo de busca">

**Resultado da busca**

<img src="evidencias/CT07-02-resultado-busca.png" width="700" alt="Resultado da busca">

</details>

## CT08 — Adicionar produto ao carrinho

- **Prioridade:** Alta
- **Pré-condição:** Carrinho vazio.
- **Passos:**
  1. Na página inicial, clicar em um produto.
  2. Na página do produto, clicar em **Add to cart**.
  3. Abrir o carrinho pelo ícone no topo da página.
- **Resultado esperado:** O produto aparece no carrinho com quantidade 1, preço unitário e total corretos.

- **Resultado obtido:** Na página do Thor Hammer ($11.14), o clique em **Add to cart** exibiu "Product added to shopping cart." e o ícone do carrinho passou a mostrar 1. No carrinho, o item aparece com Quantity 1, Price $11.14 e Total $11.14 (total geral $11.14).
- **Status:** Passou

<details>
<summary>Evidências (3 prints)</summary>

**Página do produto**

<img src="evidencias/CT08-01-pagina-produto.png" width="700" alt="Página do produto">

**Mensagem de produto adicionado**

<img src="evidencias/CT08-02-produto-adicionado.png" width="700" alt="Mensagem de produto adicionado">

**Carrinho com o produto**

<img src="evidencias/CT08-03-carrinho-com-produto.png" width="700" alt="Carrinho com o produto">

</details>

## CT09 — Remover produto do carrinho

- **Prioridade:** Média
- **Pré-condição:** Ter pelo menos um produto no carrinho (executar CT08).
- **Passos:**
  1. Abrir o carrinho.
  2. Clicar no botão de remover do produto.
- **Resultado esperado:** O produto é removido e o carrinho passa a exibir que está vazio, com total atualizado.

- **Resultado obtido:** Ao clicar no botão vermelho (X) do item, apareceu "Product deleted." e o carrinho passou a exibir "The cart is empty. Nothing to display.". O ícone do carrinho sumiu do menu.
- **Status:** Passou

<details>
<summary>Evidências (1 print)</summary>

**Carrinho vazio após remover o produto**

<img src="evidencias/CT09-01-carrinho-vazio.png" width="700" alt="Carrinho vazio após remover o produto">

</details>

## CT10 — Alterar quantidade de um produto no carrinho

- **Prioridade:** Média
- **Pré-condição:** Ter um produto no carrinho (executar CT08).
- **Passos:**
  1. Abrir o carrinho.
  2. Alterar a quantidade do produto para 3.
- **Resultado esperado:** O total da linha e o total geral são recalculados corretamente (preço unitário × 3).

- **Resultado obtido:** Com a Combination Pliers ($14.15) no carrinho, a quantidade foi alterada de 1 para 3. A linha passou a mostrar $42.45 e, depois de sair do campo, o **Total** geral também passou a $42.45. O ícone do carrinho passou a mostrar 3.
- **Observação:** Logo após digitar a quantidade, ainda com o campo em foco, a linha já mostrava $42.45, mas o Total geral continuava em $14.15. Ele só foi atualizado depois que o campo perdeu o foco. Não é defeito de cálculo, mas é um atraso que a automação deve considerar (esperar o total antes de verificar).
- **Status:** Passou

<details>
<summary>Evidências (3 prints)</summary>

**Carrinho com quantidade 1**

<img src="evidencias/CT10-01-quantidade-1.png" width="700" alt="Carrinho com quantidade 1">

**Quantidade 3: linha atualizada, total geral ainda pendente**

<img src="evidencias/CT10-02-linha-atualizada-total-pendente.png" width="700" alt="Quantidade 3: linha atualizada, total geral ainda pendente">

**Total geral atualizado**

<img src="evidencias/CT10-03-total-atualizado.png" width="700" alt="Total geral atualizado">

</details>
---

## Pontos a investigar

1. **Tamanho mínimo da senha:** testado em 17/12/2026. Uma senha de 7 caracteres (com maiúscula, minúscula, número e símbolo) foi recusada, então a validação exige 8 caracteres, como a lista de regras informa. A mensagem de erro, porém, cita mínimo de 6. Registrado como OBS-001 em [relatorios-de-bug.md](relatorios-de-bug.md).
2. **Comparar com a versão com bugs:** feito. No site normal, o menu e o perfil da conta "Ana Clara" exibem nome, sobrenome e cidade como foram cadastrados (`CT02-01-conta-ana-criada.png`), ao contrário do que ocorre na versão com bugs (BUG-001 a BUG-003).
3. **Persistência dos dados de teste:** verificado em 17 e 18/12/2026. A conta `ana.teste01@example.com` deixou de aceitar login no dia seguinte (não foi confirmado se foi apagada). A conta `carla.teste02@example.com` funcionava às 23:21 e já não existia às 00:33, pois um novo cadastro com o mesmo e-mail foi aceito às 00:52. Contas de teste não são permanentes. A automação deve criar um usuário novo, com e-mail único, a cada execução (ver INV-001 em [relatorios-de-bug.md](relatorios-de-bug.md)).
