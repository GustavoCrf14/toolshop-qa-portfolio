# Relatórios de bug

Defeitos encontrados durante a exploração do Toolshop.

- **Ambiente:** with-bugs.practicesoftwaretesting.com | Chrome 158.0.8127.108 (versão oficial, 64 bits) | Windows
- **Data da exploração:** 16/12/2026

## Resumo

| ID | Título | Severidade | Status |
|---|---|---|---|
| BUG-001 | Nome e sobrenome aparecem invertidos no perfil após o cadastro | Alta | Aberto |
| BUG-002 | Cidade informada no cadastro aparece como "City not found" no perfil | Média | Aberto |
| BUG-003 | Menu superior exibe "User Data not found" em vez do nome do usuário logado | Média | Aberto |
| BUG-004 | Rótulos "Country" e "State" estão trocados no formulário de cadastro | Média | Aberto |

Os bugs 001, 002 e 003 foram reproduzidos em duas contas diferentes (dois cadastros distintos).

## Dados usados no cadastro (BUG-001 a BUG-004)

| Campo | Cadastro 1 | Cadastro 2 |
|---|---|---|
| First name | Yasmin | Yasmin |
| Last name | Valentina | Valentina |
| Date of birth | 2001-10-12 | 2001-10-12 |
| Address | Praça Cinco de Novembro 405 | Praça Cinco de Novembro 405 |
| Postcode | 36900-970 | 36900-970 |
| City | Manhuaçu | Manhuacu (sem acento) |
| Campo rotulado "Country" (texto) | Centro | Centro |
| Campo rotulado "State" (lista) | Brazil | Brazil |
| Phone | 3339706564 | 3339706564 |
| E-mail | yasmin.valentina793@example.com | yasmin.valentina7933@example.com |
| Password | (senha de teste) | (senha de teste) |

---

### BUG-001 — Nome e sobrenome aparecem invertidos no perfil após o cadastro

- **Severidade:** Alta
- **Funcionalidade:** Cadastro / Perfil
- **Reproduzido em:** 2 de 2 cadastros
- **Pré-condições:** Não estar logado. Usar um e-mail ainda não cadastrado.
- **Passos para reproduzir:**
  1. Acessar **Sign in** e clicar em **Register your account**.
  2. Preencher o formulário com os dados da tabela acima (First name = Yasmin, Last name = Valentina).
  3. Clicar em **Register**.
  4. Fazer login com o e-mail e a senha cadastrados.
  5. Acessar **My account > Profile**.
- **Resultado atual:** **First Name** exibe "Valentina" e **Last Name** exibe "Yasmin".
- **Resultado esperado:** **First Name** = "Yasmin" e **Last Name** = "Valentina", como informado no cadastro.
- **Comparação:** No site normal, o perfil da conta "Ana Clara" exibe nome e sobrenome na ordem cadastrada (`evidencias/CT02-01-conta-ana-criada.png`).
- **Evidência:** prints abaixo.

<details>
<summary>Evidências (4 prints)</summary>

**Conta 1: dados informados no cadastro**

<img src="evidencias/BUG-001-conta1-dados-informados.png" width="700" alt="Conta 1: dados informados no cadastro">

**Conta 1: perfil exibido (nome e sobrenome invertidos, City not found)**

<img src="evidencias/BUG-001-conta1-perfil.png" width="700" alt="Conta 1: perfil exibido (nome e sobrenome invertidos, City not found)">

**Conta 2: perfil exibido**

<img src="evidencias/BUG-001-nome-sobrenome-invertidos.png" width="700" alt="Conta 2: perfil exibido">

**Comparação no site normal: perfil correto**

<img src="evidencias/CT02-01-conta-ana-criada.png" width="700" alt="Comparação no site normal: perfil correto">

</details>

### BUG-002 — Cidade informada no cadastro aparece como "City not found" no perfil

- **Severidade:** Média
- **Funcionalidade:** Cadastro / Perfil
- **Reproduzido em:** 2 de 2 cadastros
- **Pré-condições:** Mesmas do BUG-001.
- **Passos para reproduzir:**
  1. Realizar o cadastro informando uma cidade no campo **City** (ex.: "Manhuacu").
  2. Fazer login.
  3. Acessar **My account > Profile**.
- **Resultado atual:** O campo **City** exibe "City not found".
- **Resultado esperado:** O campo **City** exibe a cidade informada no cadastro.
- **Observação:** O problema ocorre tanto com "Manhuaçu" (com cedilha) quanto com "Manhuacu" (sem acento), portanto não está ligado a caracteres especiais.
- **Comparação:** No site normal, a cidade cadastrada aparece corretamente no perfil (`evidencias/CT02-01-conta-ana-criada.png`).
- **Evidência:** os mesmos prints de perfil do BUG-001 (campo City).

### BUG-003 — Menu superior exibe "User Data not found" em vez do nome do usuário logado

- **Severidade:** Média
- **Funcionalidade:** Cabeçalho / Sessão do usuário
- **Reproduzido em:** 2 de 2 cadastros
- **Pré-condições:** Usuário cadastrado.
- **Passos para reproduzir:**
  1. Fazer login com o usuário cadastrado.
  2. Observar o menu no canto superior direito na tela **My account**.
  3. Acessar **Profile** e observar o menu novamente.
- **Resultado atual:** O menu exibe "User Data not found".
- **Resultado esperado:** O menu exibe o nome do usuário logado.
- **Comparação:** No site normal, o menu exibe o nome do usuário logado (`evidencias/CT04-03-conta-apos-login.png`).
- **Evidência:** prints abaixo.

<details>
<summary>Evidências (2 prints)</summary>

**Menu exibindo User Data not found**

<img src="evidencias/BUG-003-user-data-not-found.png" width="700" alt="Menu exibindo User Data not found">

**Comparação no site normal: menu com o nome do usuário**

<img src="evidencias/CT04-03-conta-apos-login.png" width="700" alt="Comparação no site normal: menu com o nome do usuário">

</details>

### BUG-004 — Rótulos "Country" e "State" estão trocados no formulário de cadastro

- **Severidade:** Média
- **Funcionalidade:** Cadastro
- **Pré-condições:** Não estar logado.
- **Passos para reproduzir:**
  1. Acessar **Sign in** e clicar em **Register your account**.
  2. Observar os campos da linha "Country / State".
  3. Clicar na lista rotulada **State**.
- **Resultado atual:** O rótulo **Country** fica sobre um campo de texto com a dica "Your state \*", e o rótulo **State** fica sobre uma lista com a dica "Select your country \*". Ao abrir a lista rotulada **State**, ela exibe países (Bahamas, Bahrain, Brazil...). Seguindo os rótulos, o usuário digita o país no campo de estado e escolhe o estado na lista de países.
- **Resultado esperado:** O rótulo **Country** acompanha a lista de países e o rótulo **State** acompanha o campo de texto do estado.
- **Observação:** No perfil, os valores aparecem nos campos corretos (State = "Centro", Country = "BR"), o que indica que o erro está nos rótulos do formulário de cadastro.
- **Evidência:** prints abaixo.

<details>
<summary>Evidências (2 prints)</summary>

**Formulário com os rótulos Country e State trocados**

<img src="evidencias/BUG-004-country-state-trocados.png" width="700" alt="Formulário com os rótulos Country e State trocados">

**Lista rotulada State exibindo países**

<img src="evidencias/BUG-004-lista-paises-no-campo-state.png" width="700" alt="Lista rotulada State exibindo países">

</details>

## Investigações sem bug confirmado

### INV-001 — Cadastro com e-mail existente pareceu sobrescrever a conta (não reproduzido)

- **Ambiente:** practicesoftwaretesting.com (site normal) | 17/12/2026
- **O que foi observado:** Com o usuário "Pedro Henrique" (`pedro.teste@example.com`) logado em uma janela, um cadastro feito em outra janela do mesmo navegador, usando o mesmo e-mail, foi aceito. Depois disso, o perfil exibido na janela do Pedro mostrava os dados do novo cadastro (Caio Almeida), enquanto o menu continuava com o nome "Pedro Henrique".
- **Hipótese inicial:** o sistema aceita e-mail duplicado e sobrescreve a conta existente.
- **Reprodução controlada:** Uma conta nova ("Ana Clara", `ana.teste01@example.com`) foi cadastrada e, em seguida, um segundo cadastro ("Bia Lima") foi tentado com o mesmo e-mail. O sistema recusou, com a mensagem "A customer with this email address already exists."
- **Conclusão:** A validação de e-mail duplicado funciona. O comportamento inicial não se repetiu e foi descartado como bug. Explicações prováveis: (1) as duas janelas compartilhavam a sessão do navegador, então o login do Caio substituiu o token guardado e o perfil da janela do Pedro passou a carregar os dados do Caio, com o menu desatualizado; (2) a conta do Pedro, criada cerca de um dia antes, pode já não existir quando o Caio foi cadastrado.
- **Lição para os próximos testes:** para ter duas sessões ao mesmo tempo, usar janela anônima ou outro perfil do navegador.

- **Verificação de persistência (18/12/2026):** A conta "Carla Teste" (`carla.teste02@example.com`) funcionava às 23:21 de 17/12. Às 00:33 de 18/12, o login com o e-mail e a senha corretos foi recusado ("Invalid email or password"). Às 00:52, um novo cadastro com o mesmo e-mail (nome "larissa lopes") foi aceito e o login com ele funcionou. Como o site recusa e-mail repetido quando a conta existe (CT02), a conta anterior já não existia.
- **Conclusão da pendência:** As contas de teste não são permanentes e podem sumir em poucas horas. O intervalo exato não foi medido. Isso reforça a explicação (2) da conclusão acima: a conta do Pedro já podia ter sido apagada quando o Caio foi cadastrado. Para a automação, cada execução deve criar um usuário novo, com e-mail único.

<details>
<summary>Evidências (3 prints)</summary>

**Login recusado com a conta que existia na véspera**

<img src="evidencias/INV-001-01-login-recusado-conta-sumiu.png" width="700" alt="Login recusado com a conta que existia na véspera">

**Novo cadastro com o mesmo e-mail**

<img src="evidencias/INV-001-02-recadastro-mesmo-email.png" width="700" alt="Novo cadastro com o mesmo e-mail">

**Conta nova aceita (My account)**

<img src="evidencias/INV-001-03-conta-nova-aceita.png" width="700" alt="Conta nova aceita (My account)">

</details>

## Observações no site normal

### OBS-001 — Mensagem de erro da senha cita mínimo de 6 caracteres, mas a regra exige 8

- **Ambiente:** practicesoftwaretesting.com (site normal) | 17/12/2026 | Chrome 158.0.8127.108 | Windows
- **Severidade:** Baixa (texto da mensagem; a validação funciona)
- **Funcionalidade:** Cadastro
- **Passos para reproduzir:**
  1. Acessar a tela de cadastro e preencher os campos com dados válidos.
  2. Informar uma senha de 7 caracteres com maiúscula, minúscula, número e símbolo.
  3. Observar a lista de regras abaixo do campo e clicar em **Register**.
- **Resultado atual:** A regra "Be at least 8 characters long" fica sem marcação, o campo fica vermelho e a mensagem "Password must be minimal 6 characters long." aparece. O cadastro não é concluído.
- **Resultado esperado:** A mensagem de erro deve citar o mesmo mínimo da regra exibida (8 caracteres).
- **Observação:** O site recusa corretamente a senha de 7 caracteres, então a validação de tamanho funciona. A inconsistência está só no texto da mensagem (6 contra 8), o que pode confundir o usuário.
- **Evidência:** prints abaixo.

<details>
<summary>Evidências (1 print)</summary>

**Senha de 7 caracteres recusada com mensagem citando mínimo de 6**

<img src="evidencias/OBS-001-senha-7-caracteres-recusada.png" width="700" alt="Senha de 7 caracteres recusada com mensagem citando mínimo de 6">

</details>

---

## Modelo de relatório

### BUG-XXX — Título curto e objetivo

- **Severidade:** Crítica | Alta | Média | Baixa
- **Funcionalidade:** (ex.: Carrinho)
- **Reproduzido em:** (ex.: 2 de 2 tentativas)
- **Pré-condições:** (ex.: usuário logado, carrinho vazio)
- **Passos para reproduzir:**
  1. ...
- **Resultado atual:** o que aconteceu
- **Resultado esperado:** o que deveria acontecer
- **Evidência:** `evidencias/bug-xxx.png`
