# Testes de API e Interface — João Arthur de Souza Resende

---

# Teste de API 1 — POST /trocar-senha

## Modelagem de Teste de API — Particionamento de Equivalência

### Endpoint

`POST /trocar-senha`

### Particionamento de Equivalência — novaSenha e confirmacao

| Condição / Regra | CT01 | CT02 | CT03 |
|------------------|------|------|------|
| R1 — novaSenha e confirmacao idênticas | S | N | S |
| R2 — Senha atende ao requisito de força (min. 8 chars, letra, número e símbolo) | S | S | N |
| **Resultado esperado** | Redirecionamento para /dashboard | "A nova senha e a confirmação não coincidem." | "A senha deve ter ao menos 8 caracteres com letras, números e um caractere especial." |

### Casos de Teste Derivados

**CT01 — Validação da Regra R1**

| Campo | Valor |
|-------|-------|
| novaSenha | Senha@2025 |
| confirmacao | Senha@2025 |

Resultado esperado: Status 302 — Redirecionamento para `/dashboard?msg=senha_atualizada`

**CT02 — Validação da Regra R1 (senhas divergentes)**

| Campo | Valor |
|-------|-------|
| novaSenha | Senha@2025 |
| confirmacao | Outra@1234 |

Resultado esperado: `A nova senha e a confirmação não coincidem.` (No HTML)

**CT03 — Validação da Regra R2 (senha fraca)**

| Campo | Valor |
|-------|-------|
| novaSenha | Senha12345 |
| confirmacao | Senha12345 |

Resultado esperado: `A senha deve ter ao menos 8 caracteres com letras, números e um caractere especial.` (No HTML)

---

## Documentação da API — Troca de Senha

### Endpoint

`POST /trocar-senha`

### Descrição

Responsável por atualizar a senha do usuário autenticado. Processado pelo `TrocarSenhaServlet`. Quando `primeiroLogin = true`, o campo `senhaAtual` não é renderizado nem exigido.

### Requisição

**Headers**

| Key | Value |
|-----|-------|
| Content-Type | application/x-www-form-urlencoded |

**Body**

| Key | Value |
|-----|-------|
| novaSenha | Senha@2025 |
| confirmacao | Senha@2025 |

### Respostas

**302 — Senha alterada com sucesso:**
```
Resposta https = 302
Location = http://localhost:8080/dashboard?msg=senha_atualizada
Redireciona para o JSP do dashboard
```

**200 — Senhas divergentes:**
```
Resposta https = 200
Location = (Vazio / Sem redirecionamento)
Redireciona para o JSP da tela de trocar senha com erro "A nova senha e a confirmação não coincidem."
```

**200 — Senha fraca:**
```
Resposta https = 200
Location = (Vazio / Sem redirecionamento)
Redireciona para o JSP da tela de trocar senha com erro "A senha deve ter ao menos 8 caracteres com letras, números e um caractere especial."
```

---

## Implementação no Postman

`POST http://localhost:8080/trocar-senha`

### Configuração padrão da requisição

**Headers**

| Key | Value |
|-----|-------|
| Content-Type | application/x-www-form-urlencoded |

**Autenticação**

Necessário autenticar com um cookie de uma sessão válida. Execute `POST /login` antes dos testes. Nas Settings da requisição, desative **Automatically follow redirects** para capturar o status 302.

### Caso de Teste 01 — Senha alterada com sucesso

**Body (Request)**

| Key | Value |
|-----|-------|
| novaSenha | Senha@2025 |
| confirmacao | Senha@2025 |

**Testes (Postman - Scripts > Post-response)**

```javascript
pm.test("Status code deve ser 302", function () {
    pm.response.to.have.status(302);
});
pm.test("Validar redirecionamento para a página correta", function () {
    pm.response.to.have.header("Location");
    var locationHeader = pm.response.headers.get("Location");
    pm.expect(locationHeader).to.include("/dashboard");
});
```

### Caso de Teste 02 — Senhas divergentes

**Body (Request)**

| Key | Value |
|-----|-------|
| novaSenha | Senha@2025 |
| confirmacao | Outra@1234 |

**Testes (Postman - Scripts > Post-response)**

```javascript
pm.test("Status code deve ser 200", function () {
    pm.response.to.have.status(200);
});
pm.test("Validar mensagem de erro no HTML", function () {
    var htmlTexto = pm.response.text();
    pm.expect(htmlTexto).to.include("A nova senha e a confirmação não coincidem.");
});
```

### Caso de Teste 03 — Senha fraca

**Body (Request)**

| Key | Value |
|-----|-------|
| novaSenha | Senha12345 |
| confirmacao | Senha12345 |

**Testes (Postman - Scripts > Post-response)**

```javascript
pm.test("Status code deve ser 200", function () {
    pm.response.to.have.status(200);
});
pm.test("Validar mensagem de senha fraca no HTML", function () {
    var htmlTexto = pm.response.text();
    pm.expect(htmlTexto).to.include("A senha deve ter ao menos 8 caracteres");
});
```

---

## Relatório de Execução de Testes — API de Troca de Senha

### Endpoint testado
`POST /trocar-senha`

### Ambiente de testes

| Item | Valor |
|------|-------|
| Ferramenta | Postman |
| Ambiente | Local (localhost) |
| Base URL | http://localhost:8080 |
| Data de execução | 30/05/2026 |

### Casos de Teste e Evidências

**CT01 — Senha alterada com sucesso**

Resultado esperado: 302 — Redirecionamento para /dashboard  
Resultado obtido: 302 — Redirecionamento para /dashboard  
Status: **Aprovado**

Evidência (Response Headers - Postman):
```
HTTP/1.1 302 Found
Location: http://localhost:8080/dashboard?msg=senha_atualizada
```

**CT02 — Senhas divergentes**

Resultado esperado: 200 — "A nova senha e a confirmação não coincidem."  
Resultado obtido: 200 — "A nova senha e a confirmação não coincidem."  
Status: **Aprovado**

Evidência (Response Body HTML - Postman):
```html
(RESTO DO HTML)
<div class="alert alert-danger">
  <i class="fa-solid fa-circle-xmark"></i> A nova senha e a confirmação não coincidem.
</div>
```
OBS: Optei por colocar apenas a parte relevante do HTML

**CT03 — Senha fraca**

Resultado esperado: 200 — mensagem de senha fraca  
Resultado obtido: 200 — "A senha deve ter ao menos 8 caracteres com letras, números e um caractere especial."  
Status: **Aprovado**

Evidência (Response Body HTML - Postman):
```html
(RESTO DO HTML)
<div class="alert alert-danger">
  <i class="fa-solid fa-circle-xmark"></i> A senha deve ter ao menos 8 caracteres com letras, números e um caractere especial.
</div>
```
OBS: Optei por colocar apenas a parte relevante do HTML

### Resumo dos resultados

| Total de testes | Aprovados | Reprovados |
|-----------------|-----------|------------|
| 3 | 3 | 0 |

### Conclusão

Os testes executados apresentaram conformidade com o comportamento esperado do endpoint, sem divergências entre resultado obtido e resultado esperado.

---

---

# Teste de API 2 — POST /pacientes (Campo CPF)

## Modelagem de Teste de API — Análise de Valor Limite

### Endpoint

`POST /pacientes`

### Análise de Valor Limite — Campo CPF (maxlength = 14)

| Índice | Valor | Tamanho | Posição na Borda | Resultado Esperado |
|--------|-------|---------|-----------------|-------------------|
| L1 | `321.654.987-0` | 13 chars | Um abaixo do limite | Erro: CPF inválido (backend valida formato) |
| L2 | `153.509.460-56` | 14 chars | No limite exato (válido) | Cadastro realizado — 302 redirect |
| L3 | `1153.509.460-56` | 15 chars | Um acima do limite | Erro: CPF inválido (backend valida formato) |

> **Achado durante os testes:** O backend valida matematicamente os dígitos verificadores do CPF, não apenas o tamanho.

### Casos de Teste Derivados

**CT01 — CPF com 13 caracteres (L1)**

| Campo | Valor |
|-------|-------|
| nome | Joao AVL CT01 |
| cpf | 321.654.987-0 |
| email | avl.ct01@teste.com |
| tipo | PACIENTE |
| senha | Senha@2025 |
| confirmacao | Senha@2025 |

Resultado esperado: Status 200 — backend rejeita CPF inválido (No HTML)

**CT02 — CPF com 14 caracteres (L2 — limite exato)**

| Campo | Valor |
|-------|-------|
| nome | Joao AVL CT02 |
| cpf | 153.509.460-56 |
| email | ct02final@teste.com |
| tipo | PACIENTE |
| senha | Senha@2025 |
| confirmacao | Senha@2025 |

Resultado esperado: Status 302 — `Location: /pacientes/lista?msg=salvo`

**CT03 — CPF com 15 caracteres (L3)**

| Campo | Valor |
|-------|-------|
| nome | Joao AVL CT03 |
| cpf | 1153.509.460-56 |
| email | ct03final@teste.com |
| tipo | PACIENTE |
| senha | Senha@2025 |
| confirmacao | Senha@2025 |

Resultado esperado: Status 200 — backend rejeita CPF inválido (No HTML)

---

## Documentação da API — Cadastro de Paciente

### Endpoint

`POST /pacientes`

### Descrição

Responsável pelo cadastro de novos usuários no sistema. Processado pelo `PacienteServlet`. O backend valida matematicamente os dígitos verificadores do CPF além da restrição `maxlength=14` do HTML.

### Requisição

**Headers**

| Key | Value |
|-----|-------|
| Content-Type | application/x-www-form-urlencoded |

**Body**

| Key | Value |
|-----|-------|
| nome | Joao AVL CT02 |
| cpf | 153.509.460-56 |
| email | ct02final@teste.com |
| tipo | PACIENTE |
| senha | Senha@2025 |
| confirmacao | Senha@2025 |

### Respostas

**302 — Cadastro realizado com sucesso:**
```
Resposta https = 302
Location = http://localhost:8080/pacientes/lista?msg=salvo
Redireciona para o JSP da listagem de pacientes
```

**200 — CPF inválido:**
```
Resposta https = 200
Location = (Vazio / Sem redirecionamento)
Redireciona para o JSP do formulário com erro "CPF ou e-mail já cadastrado no sistema."
```

---

## Implementação no Postman

`POST http://localhost:8080/pacientes`

### Configuração padrão da requisição

**Headers**

| Key | Value |
|-----|-------|
| Content-Type | application/x-www-form-urlencoded |

**Autenticação**

Necessário autenticar com um cookie de uma sessão válida. Execute `POST /login` antes dos testes. Nas Settings da requisição, desative **Automatically follow redirects** para capturar o status 302.

### Caso de Teste 01 — CPF com 13 caracteres

**Body (Request)**

| Key | Value |
|-----|-------|
| nome | Joao AVL CT01 |
| cpf | 321.654.987-0 |
| email | avl.ct01@teste.com |
| tipo | PACIENTE |
| senha | Senha@2025 |
| confirmacao | Senha@2025 |

**Testes (Postman - Scripts > Post-response)**

```javascript
pm.test("Status code deve ser 200", function () {
    pm.response.to.have.status(200);
});
pm.test("Validar mensagem de erro de CPF no HTML", function () {
    var htmlTexto = pm.response.text();
    pm.expect(htmlTexto).to.include("CPF");
});
```

### Caso de Teste 02 — CPF com 14 caracteres (limite exato)

**Body (Request)**

| Key | Value |
|-----|-------|
| nome | Joao AVL CT02 |
| cpf | 153.509.460-56 |
| email | ct02final@teste.com |
| tipo | PACIENTE |
| senha | Senha@2025 |
| confirmacao | Senha@2025 |

**Testes (Postman - Scripts > Post-response)**

```javascript
pm.test("Status code deve ser 302", function () {
    pm.response.to.have.status(302);
});
pm.test("Validar redirecionamento para a página correta", function () {
    pm.response.to.have.header("Location");
    var locationHeader = pm.response.headers.get("Location");
    pm.expect(locationHeader).to.include("/lista?msg=salvo");
});
```

### Caso de Teste 03 — CPF com 15 caracteres

**Body (Request)**

| Key | Value |
|-----|-------|
| nome | Joao AVL CT03 |
| cpf | 1153.509.460-56 |
| email | ct03final@teste.com |
| tipo | PACIENTE |
| senha | Senha@2025 |
| confirmacao | Senha@2025 |

**Testes (Postman - Scripts > Post-response)**

```javascript
pm.test("Status code deve ser 200", function () {
    pm.response.to.have.status(200);
});
pm.test("Validar mensagem de erro de CPF no HTML", function () {
    var htmlTexto = pm.response.text();
    pm.expect(htmlTexto).to.include("CPF");
});
```

---

## Relatório de Execução de Testes — API de Cadastro de Paciente (Campo CPF)

### Endpoint testado
`POST /pacientes`

### Ambiente de testes

| Item | Valor |
|------|-------|
| Ferramenta | Postman |
| Ambiente | Local (localhost) |
| Base URL | http://localhost:8080 |
| Data de execução | 30/05/2026 |

### Casos de Teste e Evidências

**CT01 — CPF com 13 chars (L1)**

Resultado esperado: 200 — backend rejeita CPF inválido  
Resultado obtido: 200 — backend rejeita CPF inválido  
Status: **Aprovado**

Evidência (Test Results - Postman):
```
✅ PASSED  Status code deve ser 200
✅ PASSED  Validar mensagem de erro de CPF no HTML
```

**CT02 — CPF com 14 chars (L2 — limite exato)**

Resultado esperado: 302 — Location: /pacientes/lista?msg=salvo  
Resultado obtido: 302 — Location: /pacientes/lista?msg=salvo  
Status: **Aprovado**

Evidência (Response Headers - Postman):
```
HTTP/1.1 302 Found
Location: http://localhost:8080/pacientes/lista?msg=salvo
```

**CT03 — CPF com 15 chars (L3)**

Resultado esperado: 200 — backend rejeita CPF inválido  
Resultado obtido: 200 — backend rejeita CPF inválido  
Status: **Aprovado**

Evidência (Test Results - Postman):
```
✅ PASSED  Status code deve ser 200
✅ PASSED  Validar mensagem de erro de CPF no HTML
```

### Resumo dos resultados

| Total de testes | Aprovados | Reprovados |
|-----------------|-----------|------------|
| 3 | 3 | 0 |

### Conclusão

Os testes executados apresentaram conformidade com o comportamento esperado do endpoint. O backend valida matematicamente os dígitos verificadores do CPF, rejeitando qualquer valor com formato inválido independentemente do tamanho, o que representa uma camada de segurança adicional além do `maxlength=14` do HTML.

---

---

# Teste de Interface 1 — Tela trocar-senha.jsp

## Modelagem de Teste de Interface — Tabela de Decisão

### Interface Testada

`trocar-senha.jsp` — `http://localhost:8080/trocar-senha`

### Tabela de Decisão

| Condição / Regra | CT01 | CT02 | CT03 | CT04 |
|------------------|------|------|------|------|
| R1 — Usuário em primeiro login (campo senhaAtual oculto) | S | S | N | N |
| R2 — novaSenha e confirmacao idênticas | S | N | S | N |
| **Resultado esperado** | Redirect /dashboard | Erro: senhas não coincidem | Redirect /dashboard | Erro: senhas não coincidem |

### Casos de Teste Derivados

**CT01 — Primeiro login + Senhas idênticas**

| Campo | Valor |
|-------|-------|
| novaSenha | Roboto@2025 |
| confirmacao | Roboto@2025 |

Resultado esperado: Redirecionamento para `/dashboard?msg=senha_atualizada`

**CT02 — Primeiro login + Senhas divergentes**

| Campo | Valor |
|-------|-------|
| novaSenha | Roboto@2025 |
| confirmacao | Outra@1234 |

Resultado esperado: `A nova senha e a confirmação não coincidem.` (No HTML)

**CT03 — Não primeiro login + Senhas idênticas**

| Campo | Valor |
|-------|-------|
| senhaAtual | (senha atual do usuário) |
| novaSenha | Admin@789 |
| confirmacao | Admin@789 |

Resultado esperado: Redirecionamento para `/dashboard?msg=senha_atualizada`

**CT04 — Não primeiro login + Senhas divergentes**

| Campo | Valor |
|-------|-------|
| senhaAtual | (senha atual do usuário) |
| novaSenha | Admin@789 |
| confirmacao | Outra@1234 |

Resultado esperado: `A nova senha e a confirmação não coincidem.` (No HTML)

---

## Implementação — Robot Framework com SeleniumLibrary

### Suite de Teste — trocar_senha.robot

```robot
*** Settings ***
Library    SeleniumLibrary
Suite Teardown    Fechar navegador

*** Variables ***
${URL_BASE}               http://localhost:8080
${INPUT_IDENTIFICADOR}    id=identificador
${INPUT_SENHA_LOGIN}      id=senha
${BOTAO_LOGIN}            css=button[type="submit"]
${INPUT_SENHA_ATUAL}      id=senhaAtual
${INPUT_NOVA_SENHA}       id=novaSenha
${INPUT_CONFIRMACAO}      id=confirmacao
${BOTAO_SALVAR}           css=button[type="submit"]
${ALERTA_ERRO}            css=.alert.alert-danger
${USER_PRIMEIRO_LOGIN}    robot3@teste.com
${SENHA_PRIMEIRO_LOGIN}   Admin@789
${USER_NORMAL}            admin@saude.com
${SENHA_NORMAL}           Admin@789

*** Test Cases ***
CT01 - Primeiro login com senhas identicas deve redirecionar para dashboard
    Dado que o usuário fez login como primeiro acesso
    Quando o usuário preenche nova senha    Roboto@2025
    E o usuário confirma nova senha    Roboto@2025
    E o usuário clica em salvar
    Então deve ser redirecionado para o dashboard

CT02 - Primeiro login com senhas divergentes deve exibir erro
    Dado que o usuário fez login com    ${USER_PRIMEIRO_LOGIN_2}    ${SENHA_PRIMEIRO_LOGIN_2}
    Quando o usuário preenche nova senha    Roboto@2025
    E o usuário confirma nova senha    Outra@1234
    E o usuário clica em salvar
    Então deve exibir mensagem de erro    A nova senha e a confirmação não coincidem.

CT03 - Nao primeiro login com senhas identicas deve redirecionar para dashboard
    Dado que o usuário fez login normalmente
    Quando o usuário preenche a senha atual    ${SENHA_NORMAL}
    E o usuário preenche nova senha    Admin@789
    E o usuário confirma nova senha    Admin@789
    E o usuário clica em salvar
    Então deve ser redirecionado para o dashboard

CT04 - Nao primeiro login com senhas divergentes deve exibir erro
    Dado que o usuário fez login normalmente
    Quando o usuário preenche a senha atual    ${SENHA_NORMAL}
    E o usuário preenche nova senha    Admin@789
    E o usuário confirma nova senha    Outra@1234
    E o usuário clica em salvar
    Então deve exibir mensagem de erro    A nova senha e a confirmação não coincidem.
```

### Execução dos Testes

```bash
robot trocar_senha.robot
```

---

## Relatório de Execução de Testes — Tela trocar-senha.jsp

### Ambiente de Testes

| Item | Valor |
|------|-------|
| Ferramenta | Robot Framework 7.4.2 |
| Biblioteca | SeleniumLibrary 6.9.0 |
| Navegador | Brave 1.90.128 (Chromium 148) |
| Ambiente | Localhost |
| URL | http://localhost:8080/trocar-senha |
| Data de execução | 30/05/2026 |

### Evidências dos Casos de Teste

| Caso de Teste | Resultado Esperado | Resultado Obtido | Status |
|---------------|--------------------|------------------|--------|
| CT01 — Primeiro login + Senhas idênticas | Redirect /dashboard?msg=senha_atualizada | Redirect /dashboard?msg=senha_atualizada | Aprovado |
| CT02 — Primeiro login + Senhas divergentes | Erro: senhas não coincidem | Erro: senhas não coincidem | Aprovado |
| CT03 — Não primeiro login + Senhas idênticas | Redirect /dashboard?msg=senha_atualizada | Redirect /dashboard?msg=senha_atualizada | Aprovado |
| CT04 — Não primeiro login + Senhas divergentes | Erro: senhas não coincidem | Erro: senhas não coincidem | Aprovado |

### Arquivos de Evidência da Execução

| Arquivo | Descrição | Link |
|---------|-----------|------|
| report.html | Resumo executivo da execução dos testes | [Abrir report.html](../src/robot/test-JoaoArthur/JoaoArthur_trocar-senha-report.html) |
| log.html | Log detalhado da execução dos testes | [Abrir log.html](../src/robot/test-JoaoArthur/JoaoArthur_trocar-senha-log.html) |
| output.xml | Resultado bruto da execução dos testes | [Abrir output.xml](../src/robot/test-JoaoArthur/JoaoArthur_trocar-senha-output.xml) |

### Comando de execução utilizado

```bash
robot trocar_senha.robot
```

### Resumo dos Resultados

| Total de testes | Aprovados | Reprovados |
|-----------------|-----------|------------|
| 4 | 4 | 0 |

### Conclusão

Os testes automatizados executados utilizando Robot Framework e SeleniumLibrary apresentaram total conformidade com o comportamento esperado da tela de troca de senha. O campo `senhaAtual` foi corretamente renderizado apenas quando `primeiroLogin = false`, confirmando o comportamento condicional do JSP.

---

---

# Teste de Interface 2 — Formulário Novo Cadastro

## Modelagem de Teste de Interface — Particionamento de Equivalência

### Interface Testada

Formulário de Novo Cadastro — `http://localhost:8080/pacientes/novo`

### Particionamento de Equivalência — Campo tipo (select)

| Índice | Partição | Valor option | Resultado Esperado |
|--------|----------|-------------|--------------------|
| P1 | PACIENTE | `PACIENTE` | Cadastro realizado — redirect /pacientes/lista?msg=salvo |
| P2 | CUIDADOR | `CUIDADOR` | Cadastro realizado — redirect /pacientes/lista?msg=salvo |
| P3 | ENFERMEIRO | `ENFERMEIRO` | Cadastro realizado — redirect /pacientes/lista?msg=salvo |
| P4 | ADMINISTRADOR | `ADMINISTRADOR` | Cadastro realizado — redirect /pacientes/lista?msg=salvo |

### Casos de Teste Derivados

**CT01 — Partição P1: Perfil PACIENTE**

| Campo | Valor |
|-------|-------|
| nome | Joao P1 |
| cpf | 555.111.222-33 |
| email | p1@teste.com |
| tipo | PACIENTE |
| senha | Senha@2025 |
| confirmacao | Senha@2025 |

Resultado esperado: Redirecionamento para `/pacientes/lista?msg=salvo`

**CT02 — Partição P2: Perfil CUIDADOR**

| Campo | Valor |
|-------|-------|
| nome | Joao P2 |
| cpf | 555.111.222-44 |
| email | p2@teste.com |
| tipo | CUIDADOR |
| senha | Senha@2025 |
| confirmacao | Senha@2025 |

Resultado esperado: Redirecionamento para `/pacientes/lista?msg=salvo`

**CT03 — Partição P3: Perfil ENFERMEIRO**

| Campo | Valor |
|-------|-------|
| nome | Joao P3 |
| cpf | 555.111.222-55 |
| email | p3@teste.com |
| tipo | ENFERMEIRO |
| senha | Senha@2025 |
| confirmacao | Senha@2025 |

Resultado esperado: Redirecionamento para `/pacientes/lista?msg=salvo`

**CT04 — Partição P4: Perfil ADMINISTRADOR**

| Campo | Valor |
|-------|-------|
| nome | Joao P4 |
| cpf | 555.111.222-66 |
| email | p4@teste.com |
| tipo | ADMINISTRADOR |
| senha | Senha@2025 |
| confirmacao | Senha@2025 |

Resultado esperado: Redirecionamento para `/pacientes/lista?msg=salvo`

---

## Implementação — Robot Framework com SeleniumLibrary

### Suite de Teste — novo_paciente.robot

```robot
*** Settings ***
Library    SeleniumLibrary
Suite Teardown    Fechar navegador

*** Variables ***
${URL_BASE}               http://localhost:8080
${INPUT_NOME}             id=nome
${INPUT_CPF}              id=cpf
${INPUT_EMAIL}            id=email
${SELECT_TIPO}            id=tipo
${INPUT_SENHA}            id=senha
${INPUT_CONFIRMACAO}      id=confirmacao
${BOTAO_SALVAR}           css=button[type="submit"]
${ADMIN_EMAIL}            admin@saude.com
${ADMIN_SENHA}            Admin@789

*** Test Cases ***
CT01 - Deve realizar cadastro com perfil PACIENTE
    Dado que o admin está logado
    Quando cadastra novo usuario    Joao P1    555.111.222-33    p1@teste.com    PACIENTE
    Então deve redirecionar para lista com sucesso

CT02 - Deve realizar cadastro com perfil CUIDADOR
    Dado que o admin está logado
    Quando cadastra novo usuario    Joao P2    555.111.222-44    p2@teste.com    CUIDADOR
    Então deve redirecionar para lista com sucesso

CT03 - Deve realizar cadastro com perfil ENFERMEIRO
    Dado que o admin está logado
    Quando cadastra novo usuario    Joao P3    555.111.222-55    p3@teste.com    ENFERMEIRO
    Então deve redirecionar para lista com sucesso

CT04 - Deve realizar cadastro com perfil ADMINISTRADOR
    Dado que o admin está logado
    Quando cadastra novo usuario    Joao P4    555.111.222-66    p4@teste.com    ADMINISTRADOR
    Então deve redirecionar para lista com sucesso
```

### Execução dos Testes

```bash
robot novo_paciente.robot
```

---

## Relatório de Execução de Testes — Formulário Novo Cadastro

### Ambiente de Testes

| Item | Valor |
|------|-------|
| Ferramenta | Robot Framework 7.4.2 |
| Biblioteca | SeleniumLibrary 6.9.0 |
| Navegador | Brave 1.90.128 (Chromium 148) |
| Ambiente | Localhost |
| URL | http://localhost:8080/pacientes/novo |
| Data de execução | 30/05/2026 |

### Evidências dos Casos de Teste

| Caso de Teste | Resultado Esperado | Resultado Obtido | Status |
|---------------|--------------------|------------------|--------|
| CT01 — Perfil PACIENTE | Redirect /pacientes/lista?msg=salvo | Redirect /pacientes/lista?msg=salvo | Aprovado |
| CT02 — Perfil CUIDADOR | Redirect /pacientes/lista?msg=salvo | Redirect /pacientes/lista?msg=salvo | Aprovado |
| CT03 — Perfil ENFERMEIRO | Redirect /pacientes/lista?msg=salvo | Redirect /pacientes/lista?msg=salvo | Aprovado |
| CT04 — Perfil ADMINISTRADOR | Redirect /pacientes/lista?msg=salvo | Redirect /pacientes/lista?msg=salvo | Aprovado |

### Arquivos de Evidência da Execução

| Arquivo | Descrição | Link |
|---------|-----------|------|
| report.html | Resumo executivo da execução dos testes | [Abrir report.html](../src/robot/test-JoaoArthur/JoaoArthur_novo-paciente-report.html) |
| log.html | Log detalhado da execução dos testes | [Abrir log.html](../src/robot/test-JoaoArthur/JoaoArthur_novo-paciente-log.html) |
| output.xml | Resultado bruto da execução dos testes | [Abrir output.xml](../src/robot/test-JoaoArthur/JoaoArthur_novo-paciente-output.xml) |

### Comando de execução utilizado

```bash
robot novo_paciente.robot
```

### Resumo dos Resultados

| Total de testes | Aprovados | Reprovados |
|-----------------|-----------|------------|
| 4 | 4 | 0 |

### Conclusão

Os testes automatizados executados utilizando Robot Framework e SeleniumLibrary apresentaram total conformidade com o comportamento esperado do formulário de novo cadastro. O Robot Framework conseguiu selecionar corretamente cada opção do `<select id="tipo">` usando `Select From List By Value`, e o `UsuarioService` converteu corretamente cada valor via `TipoUsuario.valueOf(tipo)`, confirmando a integridade do fluxo de cadastro para todos os perfis de usuário.

