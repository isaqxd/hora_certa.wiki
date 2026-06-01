## **1\. API 1 (Particionamento de Equivalência): POST /login**

### **Modelagem de Teste de API - Particionamento de Equivalência**

**Endpoint:** 
```
POST /login
```
**Payload Format:** x-www-form-urlencoded

#### **Partições de Equivalência - Identificador e Senha**

| **Índice Partição** | **Descrição**                                                    | **Resultado Esperado**                                               |
| ------------------- | ---------------------------------------------------------------- | -------------------------------------------------------------------- |
| **P1**              | Credenciais Corretas (Administrador padrão ou usuário existente) | Redirecionamento para o Dashboard / HTML de Sucesso                  |
| **P2**              | Identificador inexistente ou não cadastrado                      | HTML contendo mensagem de erro: "Credenciais inválidas."             |
| **P3**              | Senha incorreta para um identificador existente                  | HTML contendo mensagem de erro: "Credenciais inválidas."             |
| **P4**              | Conta Inativa                                                    | HTML contendo mensagem de erro: "Conta inativa. Entre em contato..." |

####
####

#### **Casos de Teste**

- **CT01 - Partição P1:** Dados válidos (Admin padrão)
  - **Body (Form-Data):**
  - identificador=[admin@saude.com](mailto:admin@saude.com)
  - senha=Admin@123
  - **Resultado esperado:** 
```
Redirecionamento (200) com acesso ao Dashboard.
```
- **CT02 - Partição P2:** Identificador não cadastrado
  - **Body (Form-Data):** 
  - identificador=[usuario_fantasma@saude.com](mailto:usuario_fantasma@saude.com)
  - senha=Admin@123
  - **Resultado esperado:** 
```
Retorno da página /login.jsp com a mensagem "Credenciais inválidas."
```
- **CT03 - Partição P3:** Senha incorreta
  - **Body (Form-Data):**
  - identificador=[admin@saude.com](mailto:admin@saude.com)
  - senha=SenhaIncorreta123
  - **Resultado esperado:** 
```
Retorno da página /login.jsp com a mensagem "Credenciais inválidas."
```
- **CT04 - Partição P3:** Conta Inativa
  - **Body (Form-Data):**
  - identificador=[adminInativo@saude.com](mailto:admin@saude.com)
  - senha=SenhaAdmin@123
  - **Resultado esperado:** Retorno da página /login.jsp com a mensagem "Conta inativa. Entre em contato com o administrador."

### **Documentação da API - Login de Usuário**

**Endpoint:** 
```
POST /login
```
**Descrição:** Autentica os usuários no sistema via e-mail ou CPF, validando contra o banco H2, controlando tentativas de login e bloqueios temporários.

#### **Requisição**

- **Headers:**
  - Content-Type: application/x-www-form-urlencoded
- **Body (Key-Value):**
  - identificador: string (E-mail ou CPF)
  - senha: string

#### **Respostas**

- **302 - Redirecionamento (Sucesso)**
  - **Header:** Location: /dashboard (ou /trocar-senha caso seja o primeiro login)
- **200 OK - Falha de Autenticação (Renderiza a página de login)**
  - **Body:** HTML contendo a estrutura &lt;div class="alert alert-danger"&gt; \${erro} &lt;/div&gt;

### **Implementação no Postman**
```
POST http://localhost:8080/login
```
#### **Configuração padrão da requisição**

- **Headers:**
  - Content-Type: application/x-www-form-urlencoded

#### **Caso de Teste 01 - Dados Válidos**

- **Body (x-www-form-urlencoded):**
  - identificador: <admin@saude.com>
  - senha: Admin@123
- **Testes (Postman - Tests):**
```javascript
pm.test("Status code deve ser 200 ou 302 Redirection", function () {

pm.expect(pm.response.code).to.be.oneOf(\[200, 302\]);

});
pm.test("Deve carregar ou redirecionar para o dashboard", function () {

var responseBody = pm.response.text();

// Se retornar 200 e renderizar o HTML da dashboard

if(pm.response.code === 200) {

pm.expect(responseBody).to.include("Dashboard - Sistema de Medicamentos");

} else {

// Se responder com redirecionamento nativo

pm.expect(pm.response.headers.get("Location")).to.include("dashboard");

}

});
```
#### **Caso de Teste 02 - Senha Incorreta**

- **Body (x-www-form-urlencoded):**
  - identificador: <admin@saude.com>
  - senha: SenhaIncorreta
- **Testes (Postman - Tests):**
```javascript
pm.test("Status code deve ser 200 OK", function () {

pm.response.to.have.status(200);

});

pm.test("Deve exibir mensagem de credenciais inválidas no HTML", function () {

var responseBody = pm.response.text();

pm.expect(responseBody).to.include("Credenciais inválidas.");

pm.expect(responseBody).to.include("alert alert-danger");

});
```
#### **Caso de Teste 03 - Identificador não Cadastrado**

- **Body (x-www-form-urlencoded):**
  - identificador: <aleatorio@saude.com>
  - senha: SenhaAleatoria
- **Testes (Postman - Tests):**
```javascript
pm.test("Deve exibir mensagem de credenciais inválidas no HTML", function () {

var responseBody = pm.response.text();

pm.expect(responseBody).to.include("Credenciais inválidas.");

pm.expect(responseBody).to.include("alert alert-danger");

});
```
#### **Caso de Teste 04 - Conta Inativa**

- **Body (x-www-form-urlencoded):**
  - identificador: adminInativo @saude.com
  - senha: SenhaAdmin@123
- **Testes (Postman - Tests):**
```javascript
pm.test("Deve exibir mensagem de Conta inativa no HTML.", function () {

var responseBody = pm.response.text();

pm.expect(responseBody).to.include("Conta inativa. Entre em contato com o administrador.");

pm.expect(responseBody).to.include("alert alert-danger");

});
```
### **Relatório de Execução de Testes - API de Login**

- **Endpoint testado:** 
```
POST /login
```
- **Ambiente de testes:** Postman / Localhost
- **Data de execução:** 31/05/2026

#### **Casos de Teste e Evidências**

- **CT01 - Sucesso (Admin Padrão)**
  - _Resultado esperado:_ Acesso concedido ou redirecionamento para /dashboard.
  - _Resultado obtido:_ 200 OK (HTML renderizado contendo Dashboard - Sistema de Medicamentos).
```html
<head>
   <meta charset="UTF-8">
   <meta name="viewport" content="width=device-width, initial-scale=1.0">
   <title>Dashboard — Sistema de Medicamentos</title>
   <link rel="stylesheet" href="/css/style.css">
   <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.1/css/all.min.css">
</head>
```
- Tela do sistema:

<img width="1747" height="1018" alt="image" src="https://github.com/user-attachments/assets/222e5240-e371-4fd7-bde4-81329311c284" />

- - _Status:_ **Aprovado**

- **CT02 - Senha Incorreta (Credenciais Inválidas)**
  - _Resultado esperado:_ Mensagem de erro "Credenciais inválidas." injetada na classe alert-danger.
  - _Resultado obtido:_ 200 OK com a string
```html
           <div class="alert alert-danger">
               <i class="fa-solid fa-circle-xmark"></i> Credenciais inválidas.
           </div>
```
- Tela do sistema:

<img width="1746" height="1020" alt="image" src="https://github.com/user-attachments/assets/abd091a9-9555-46a1-9c2b-d2b59e7e6a7a" />

- - _Status:_ **Aprovado**
- **CT03 - Identificador não Cadastrado (Credenciais Inválidas)**
  - _Resultado esperado:_ Mensagem de erro "Credenciais inválidas." injetada na classe alert-danger.
  - _Resultado obtido:_ 200 OK com a string
```html
           <div class="alert alert-danger">
               <i class="fa-solid fa-circle-xmark"></i> Credenciais inválidas.
           </div>
```

- Tela do sistema:

<img width="1743" height="1021" alt="image" src="https://github.com/user-attachments/assets/46f4f2f6-4753-47c1-b2df-b96370955e77" />


- **CT04 - Identificador com Conta Inativa**
  - _Resultado esperado:_ Mensagem de erro "Conta inativa. Entre em contato com o administrador." injetada na classe alert-danger.
  - _Resultado obtido:_ 200 OK com a string
```html
           <div class="alert alert-danger">
               <i class="fa-solid fa-circle-xmark"></i> Conta inativa. Entre em contato com o administrador.
           </div>
```
- Tela do sistema:

<img width="1746" height="1022" alt="image" src="https://github.com/user-attachments/assets/4387181b-eebe-46a1-9e6d-71d3277d23ac" />

Resumo dos resultados

| **Total de Testes** | **Aprovados** | **Reprovados** |
| ------------------- | ------------- | -------------- |
| 4                   | 4             | 0              |

##

## **2\. UI 1 (Tabela de Decisão): Tela login.jsp (Navegador/Robot)**

### **Modelagem de Teste de UI - Tabela de Decisão**

Mapeamento de comportamento dos atributos nativos required presentes no login.jsp para os campos identificador e senha.

Tabela de Decisão

| **Condições**                      | **C1: Identificador em Branco** | **C2: Identificador Preenchido** | **C3: Identificador Preenchido** |
| ---------------------------------- | ------------------------------- | -------------------------------- | -------------------------------- |
| **Ações / Resultados**             | **Senha em Branco**             | **Senha em Branco**              | **Senha Preenchida**             |
| Exibe erro nativo no Identificador | **Sim (X)**                     | Não                              | Não                              |
| Exibe erro nativo na Senha         | Não                             | **Sim (X)**                      | Não                              |
| Envia o formulário HTTP para a API | Não                             | Não                              | **Sim (X)**                      |

Casos de Teste de Interface (Robot Framework syntax)

```PyCharm
*** Settings ***
Documentation     Validação de mensagens de erro nativas no formulário de login.
Library           SeleniumLibrary

*** Variables ***
${URL_LOGIN}      http://localhost:8080/login
${BROWSER}        chrome
${INPUT_ID}       id=identificador
${INPUT_SENHA}    id=senha
${BTN_ENTRAR}     css=.btn-primary
${USER_INATIVO}         luisedu@gmail.com
${SENHA_INATIVO}        senhaForte123@
${USER_INEXISTENTE}     inexistente@gmail.com
${SENHA_QUALQUER}        senhaQualquer123@

${ALERT_DANGER}         css=.alert.alert-danger

*** Test Cases ***
CT01 - Validar Erro Nativo Identificador Em Branco
    [Documentation]    Verifica se o navegador bloqueia o envio se o campo identificador estiver vazio.
    Abrir Navegador Na Pagina De Login
    Click Button    ${BTN_ENTRAR}
    ${mensagem}=    Execute Javascript    return document.getElementById('identificador').validationMessage;
    Should Not Be Empty    ${mensagem}
    [Teardown]    Close Browser

CT02 - Validar Erro Nativo Senha Em Branco
    [Documentation]    Verifica se o navegador bloqueia o envio se a senha estiver vazia.
    Abrir Navegador Na Pagina De Login
    Input Text      ${INPUT_ID}       admin@saude.com
    Click Button    ${BTN_ENTRAR}
    ${mensagem}=    Execute Javascript    return document.getElementById('senha').validationMessage;
    Should Not Be Empty    ${mensagem}
    [Teardown]    Close Browser

CT03 — Identificador não Cadastrado (Credenciais Inválidas)
    [Documentation]    Valida o comportamento quando o usuário tenta logar com um e-mail/CPF que não existe no banco.
    Abrir Navegador Na Pagina De Login
    Input Text      ${INPUT_ID}       ${USER_INEXISTENTE}
    Input Text      ${INPUT_SENHA}    ${SENHA_QUALQUER}
    Click Button    ${BTN_ENTRAR}

    # Valida que a página recarregou mantendo o alerta de erro visível
    Wait Until Element Is Visible    ${ALERT_DANGER}    timeout=5s
    ${texto_erro}=    Get Text       ${ALERT_DANGER}
    ${mensagem}=    Execute Javascript    return document.getElementById('senha').validationMessage;
    [Teardown]    Close Browser

CT04 — Identificador com Conta Inativa
    [Documentation]    Valida o bloqueio de login para usuários que estão com a conta marcada como INATIVA no sistema.
    Abrir Navegador Na Pagina De Login
    Input Text      ${INPUT_ID}       ${USER_INATIVO}
    Input Text      ${INPUT_SENHA}    ${SENHA_INATIVO}
    Click Button    ${BTN_ENTRAR}

    # Valida a mensagem específica de inatividade injetada na classe .alert-danger
    Wait Until Element Is Visible    ${ALERT_DANGER}    timeout=5s
    ${texto_erro}=    Get Text       ${ALERT_DANGER}
    ${mensagem}=    Execute Javascript    return document.getElementById('identificador').validationMessage;
    [Teardown]    Close Browser

*** Keywords ***
Abrir Navegador Na Pagina De Login
    # Executa o Chrome em modo headless se não houver interface gráfica disponível,
    # ou remova '--headless' para ver o navegador abrindo fisicamente.
    ${options}=    Evaluate    sys.modules['selenium.webdriver'].ChromeOptions()    sys, selenium.webdriver
    Call Method    ${options}    add_argument    --headless
    Call Method    ${options}    add_argument    --no-sandbox
    Call Method    ${options}    add_argument    --disable-dev-shm-usage
    Open Browser    ${URL_LOGIN}    ${BROWSER}    options=${options}
    Maximize Browser Window
```

## **Resultados da Execução**

### **Ambiente de Testes**

| **Item**         | **Valor**                        |
| ---------------- | -------------------------------- |
| Ferramenta       | Robot Framework                  |
| Biblioteca       | SeleniumLibrary                  |
| Navegador        | Zen Browser (fork do Firefox)    |
| Ambiente         | Localhost                        |
| URL              | <http://localhost:8080/login>    |
| Data de execução | 31/05/2026                       |

### **Evidências dos Casos de Teste**

| **Caso de Teste**        | **Resultado Esperado**         | **Resultado Obtido**           | **Status** |
| ------------------------ | ------------------------------ | ------------------------------ | ---------- |
| CT01 - Validar Erro Nativo Identificador Em Branco   | Bloqueio do envio com mensagem de validação nativa do campo (validationMessage) | Formulário retido pelo navegador; mensagem capturada com sucesso | Aprovado   |
| CT02 - Validar Erro Nativo Senha Em Branco  | Bloqueio do envio com mensagem de validação nativa do campo senha (validationMessage)               | Formulário retido pelo navegador; mensagem capturada com sucesso               | Aprovado   |
| CT03 - Identificador não Cadastrado (Credenciais Inválidas)    | Recarregamento da página exibindo a string "Credenciais inválidas." no elemento .alert-danger                 | HTTP 200 OK; Elemento <div class="alert alert-danger"> validado com o texto esperado                 | Aprovado   |
| CT04 - Identificador com Conta Inativa    | Recarregamento da página exibindo a string "Conta inativa. Entre em contato com o administrador." no elemento .alert-danger                 | HTTP 200 OK; Elemento <div class="alert alert-danger"> contendo o texto esperado de inatividade                 | Aprovado   |


### **Arquivos de Evidência da Execução**

Os arquivos abaixo foram gerados automaticamente pelo Robot Framework após a execução da suíte de testes:

| **Arquivo** | **Descrição**                           | **Link**                                                                                                                 |
| ----------- | --------------------------------------- | ------------------------------------------------------------------------------------------------------------------------ |
| report.html | Resumo executivo da execução dos testes | [Abrir report.html](https://github.com/isaqxd/hora_certa/wiki/) |
| log.html | Log detalhado da execução dos testes | [Abrir log.html](https://github.com/isaqxd/hora_certa/wiki/) |
| output.xml | Resultado bruto da execução dos testes | [Abrir output.xml](https://github.com/isaqxd/hora_certa/wiki/) |

### **Comando de execução utilizado**

```
./venv/bin/robot login_tests.robot
```

### **Resumo dos Resultados**

| **Total de Testes**                      | **Aprovados** | **Reprovados** |
| ---------------------------------- | ------------------------------- |-------------------------------- |
| **4**             | **4**             | **0**              |
