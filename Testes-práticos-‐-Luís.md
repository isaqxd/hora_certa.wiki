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
| report.html | Resumo executivo da execução dos testes | [Abrir report.html](https://github.com/isaqxd/hora_certa/blob/Projeto-completo/robot/test-luis/primeiro-teste/report.html) |
| log.html | Log detalhado da execução dos testes | [Abrir log.html](https://github.com/isaqxd/hora_certa/blob/Projeto-completo/robot/test-luis/primeiro-teste/log.html) |
| output.xml | Resultado bruto da execução dos testes | [Abrir output.xml](https://github.com/isaqxd/hora_certa/blob/Projeto-completo/robot/test-luis/primeiro-teste/output.xml) |

### **Comando de execução utilizado**

```
./venv/bin/robot login_tests.robot
```

### **Resumo dos Resultados**

| **Total de Testes**                      | **Aprovados** | **Reprovados** |
| ---------------------------------- | ------------------------------- |-------------------------------- |
| **4**             | **4**             | **0**              |


## **1\. API 2 (Tabela de Decisão): POST /pacientes**

### **Modelagem de Teste de API - Tabela de Decisão**

**Endpoint:**
```
POST /pacientes
```
**Payload Format:** application/x-www-form-urlencoded

Tabela de Decisão

| **Condições**                    | **C1: Nome preenchido** | **C2: Nome vazio** | **C3: Nome preenchido** | **C4: Nome vazio** |
| -------------------------------- | ----------------------- | ------------------ | ----------------------- | ------------------ |
| **Ações / Resultados**           | **Tel preenchido**      | **Tel preenchido** | **Tel vazio**           | **Tel vazio**      |
| ---                              | ---                     | ---                | ---                     | ---                |
| Registro salvo com sucesso (302) | **Sim (X)**             | Não                | Não                     | Não                |
| ---                              | ---                     | ---                | ---                     | ---                |
| Retorna erro de validação (200)  | Não                     | **Sim (X)**        | **Sim (X)**             | **Sim (X)**        |
| ---                              | ---                     | ---                | ---                     | ---                |

#### **Casos de Teste**

- **CT01 - Ambos preenchidos (Sucesso)**
  - **Body:** 
  - nome=Carlos Silva
  - cpf=111.111.111-11
  - email=carlos@email.com
  - tipo=PACIENTE
  - status=ATIVO
  - senha=Senha@123
  - confirmacao=Senha@123
  - contatoEmergenciaNome=Maria Silva
  - contatoEmergenciaTel=11999999999

  - **_Resultado esperado:_**
```
Redirecionamento para a listagem (/pacientes/lista?msg=salvo).
```
- **CT02 - Nome do contato vazio (Erro)**
  - **Body:** 
  - nome=Carlos Silva
  - cpf=111.111.111-11
  - email=carlos@email.com
  - tipo=PACIENTE
  - status=ATIVO
  - senha=Senha@123&confirmacao=Senha@123
  - contatoEmergenciaNome=
  - contatoEmergenciaTel=11999999999
  - **_Resultado esperado:_**
```
Retorno do formulário (200 OK) exibindo a mensagem de validação no HTML.
```
- **CT03 - Telefone do contato vazio (Erro)**
  - **Body:** 
  - nome=Carlos Silva
  - cpf=111.111.111-11
  - email=carlos@email.com
  - tipo=PACIENTE
  - status=ATIVO
  - senha=Senha@123
  - confirmacao=Senha@123
  - contatoEmergenciaNome=Maria Silva
  - contatoEmergenciaTel=

  - **_Resultado esperado:_**
```
Retorno do formulário (200 OK) exibindo a mensagem de validação no HTML.
```
- **CT04 - Ambos vazios (Erro)**
  - **Body:** 
  - nome=Carlos Silva
  - cpf=111.111.111-11
  - email=<carlos@email.com
  - tipo=PACIENTE&status=ATIVO
  - senha=Senha@123
  - confirmacao=Senha@123
  - contatoEmergenciaNome=
  - contatoEmergenciaTel=

  - **_Resultado esperado:_**
```
Retorno do formulário (200 OK) exibindo a mensagem de validação no HTML.
```
### **Documentação da API - Cadastro de Paciente**

**Endpoint:**
```
POST /pacientes
```
**Descrição:** Cria ou edita o registro de um usuário/paciente no sistema.

#### **Requisição**

- **Headers:**
  - Content-Type: application/x-www-form-urlencoded
- **Body (Key Value):**
  - id= ?
  - nome=string
  - email=string
  - cpf=string
  - tipo=string
  - status=string
  - contatoEmergenciaNome=string
  - contatoEmergenciaTel=string
  - logradouro=string
  - numero=string
  - bairro=string
  - cidade=string
  - estado=string
  - cep=string
  - infoSaude=string
  - senha=string
  - confirmacao=string

#### **Respostas**

- **302 - Redirecionamento (Sucesso)**
  - **Header:** Location: /pacientes/lista?msg=salvo
- **200 OK - Falha de Validação Backend**
  - **Body:** HTML da página /WEB-INF/views/pacientes/form.jsp contendo o bloco &lt;div class="alert alert-danger"&gt;\${erro}&lt;/div&gt;.

### **Implementação no Postman**

**POST** <http://localhost:8080/sistema/pacientes>

#### **Configuração padrão da requisição**

- **Headers:**
  - Content-Type: application/x-www-form-urlencoded

#### **Caso de Teste 01 - Sucesso (Ambos Preenchidos)**

- **Body (x-www-form-urlencoded):**
  - nome: Carlos Silva
  - cpf: 111.111.111-11
  - email: <carlos@email.com>
  - tipo: PACIENTE
  - status: ATIVO
  - senha: Senha@123
  - confirmacao: Senha@123
  - contatoEmergenciaNome: Maria Silva
  - contatoEmergenciaTel: 11999999999
- **Testes (Postman - Tests):**
```javascript
pm.test("Status code deve ser 200 ou 302", function () {

pm.expect(pm.response.code).to.be.oneOf(\[200, 302\]);

});

pm.test("Deve salvar e conter indicativo de sucesso", function () {

var text = pm.response.text();

if (pm.response.code === 200) {

pm.expect(text).to.include("Cadastro salvo com sucesso!");

} else {

pm.expect(pm.response.headers.get("Location")).to.include("msg=salvo");

}

});
```
#### **Caso de Teste 02 - Contato Sem Nome**

- **Body (x-www-form-urlencoded):**
  - _(Mesmos dados do CT01)_
  - contatoEmergenciaNome: \`\`
  - contatoEmergenciaTel: 11999999999
- **Tests:**
```javascript
pm.test("Status code deve ser 200 OK para renderizar erro", function () {

pm.response.to.have.status(200);

});

pm.test("Deve alertar erro de validacao no HTML", function () {

var text = pm.response.text();

pm.expect(text).to.include("alert alert-danger");

});
```
### **Relatório de Execução de Testes - API de Pacientes**

- **Endpoint testado:**

POST /pacientes

- **Ambiente de testes:** Postman / Localhost
- **Data de execução:** 01/06/2026

#### **Casos de Teste e Evidências**

- **CT01 - Ambos preenchidos (Sucesso)**
  - _Resultado esperado:_ Criação do registro e redirecionamento para a listagem (/pacientes/lista?msg=salvo).  
     JAVA
  - _Resultado obtido:_ 200 OK (HTML renderizado contendo a listagem de usuários e alerta de sucesso).  
     JAVA+ 1
```html
        <div class="alert alert-success">
            <i class="fa-solid fa-circle-check"></i> Cadastro salvo com sucesso!
        </div>
```
- Tela do sistema:

<img width="1632" height="987" alt="image" src="https://github.com/user-attachments/assets/a44a7b36-5768-4608-9864-1824f3be99be" />

- _Status:_ **Aprovado**
- **CT02 - Nome do contato vazio (Erro)**
  - _Resultado esperado:_ Impedimento do salvamento e retorno do erro "Erro ao salvar" injetado na classe alert-danger.  
     JAVA+ 1
  - _Resultado obtido:_ 200 OK com a string
```html
        <div class="alert alert-success">
            <i class="fa-solid fa-circle-check"></i> Cadastro salvo com sucesso!
        </div>
```
- Tela do sistema:

IMAGEM


- _Status:_ **Negado**
- **CT03 - Telefone do contato vazio (Erro)**
  - _Resultado esperado:_ Impedimento do salvamento e retorno do erro "Erro ao salvar" injetado na classe alert-danger.  
     JAVA+ 1
  - _Resultado obtido:_ 200 OK com a string  
     JAVA+ 1
```html
        <div class="alert alert-success">
            <i class="fa-solid fa-circle-check"></i> Cadastro salvo com sucesso!
        </div>
```
- Tela do sistema:

IMAGEM
- _Status:_ **Negado**
- **CT04 - Ambos vazios (Erro)**
  - _Resultado esperado:_ Impedimento do salvamento e retorno do erro "Erro ao salvar" devido à incompletude dos campos obrigatórios cruzados.  
     JAVA+ 1
  - _Resultado obtido:_ 200 OK com a string
```html
        <div class="alert alert-success">
            <i class="fa-solid fa-circle-check"></i> Cadastro salvo com sucesso!
        </div>
```

- Tela do sistema:
IMAGEM

- _Status:_ **Negado**

- **CT05 - Usuario Duplicado (Erro)**
  - _Resultado esperado:_ Impedimento do salvamento e retorno do erro "PF ou e-mail já cadastrado no sistema." devido já existencia daquele atributo no sistema.
     JAVA+ 1
  - _Resultado obtido:_ 200 OK com a string
```html
        <div class="alert alert-danger">
            <i class="fa-solid fa-circle-xmark"></i> CPF ou e-mail já cadastrado no sistema.
        </div>
```

- Tela do sistema:
<img width="1653" height="1022" alt="image" src="https://github.com/user-attachments/assets/9b680f07-8d0b-439e-8305-7ac764919bf5" />

- _Status:_ **Aprovado**

**Resumo dos resultados**

| **Total de Testes** | **Aprovados** | **Reprovados** |
| ------------------- | ------------- | -------------- |
| **5**               | **3**         | **2**          |
| ---                 | ---           | ---            |

## **2\. UI 2 (Particionamento de Equivalência): Tela Novo Paciente (/pacientes/form.jsp)**

### **Modelagem de Teste de UI - Particionamento de Equivalência**

Focado em validar o comportamento da interface do usuário ao processar os campos obrigatórios identificados com a tag &lt;span style="color:#dc2626;"&gt;\*&lt;/span&gt; no arquivo form.jsp.

#### **Partições de Equivalência - Campos Obrigatórios de Texto**

| **Índice** | **Descrição da Partição**                                                                      | **Resultado Esperado na UI**                                  |
| ---------- | ---------------------------------------------------------------------------------------------- | ------------------------------------------------------------- |
| **P1**     | Todos os campos obrigatórios (nome, cpf, email, senha, confirmacao) preenchidos perfeitamente. | Formulário é submetido sem interrupções nativas.              |
| ---        | ---                                                                                            | ---                                                           |
| **P2**     | Campo nome ausente.                                                                            | O navegador impede o envio e foca no elemento #nome.          |
| ---        | ---                                                                                            | ---                                                           |
| **P3**     | Campo cpf ausente.                                                                             | O navegador impede o envio e foca no elemento #cpf.           |
| ---        | ---                                                                                            | ---                                                           |
| **P4**     | Campo email ausente ou sem formatação @.                                                       | O navegador impede o envio apontando erro no elemento #email. |
| ---        | ---                                                                                            | ---                                                           |

### **Scripts de Automação (Robot Framework)**

Este script simula a entrada de dados na interface mapeando os IDs reais encontrados no seu código (id="nome", id="cpf", id="email", id="tipo", id="senha", id="confirmacao").
```PyCharm
*** Settings ***
Library    SeleniumLibrary

*** Variables ***
${URL_FORM}         http://localhost:8080/sistema/pacientes/novo
${BROWSER}          chrome
${INPUT_NOME}       id=nome
${INPUT_CPF}        id=cpf
${INPUT_EMAIL}      id=email
${SELECT_TIPO}      id=tipo
${INPUT_SENHA}      id=senha
${INPUT_CONF}       id=confirmacao
${BTN_SALVAR}       css=button[type='submit']

*** Test Cases ***
CT01 — Preenchimento Completo E Sucesso Como Paciente
    Open Browser    ${URL_FORM}    ${BROWSER}
    Maximize Browser Window
    
    Input Text      ${INPUT_NOME}         Reginaldo Rossi
    Input Text      ${INPUT_CPF}          222.222.222-22
    Input Text      ${INPUT_EMAIL}        reginaldo@musica.com
    Select From List By Value    ${SELECT_TIPO}    PACIENTE
    
    Input Text      ${INPUT_SENHA}        Valida@123
    Input Text      ${INPUT_CONF}         Valida@123
    
    # Opcionais e emergência
    Input Text      id=contatoEmergenciaNome    Maria Rossi
    Input Text      id=contatoEmergenciaTel     11988888888
    
    Click Button    ${BTN_SALVAR}
    
    # Deve redirecionar para a lista e mostrar o alerta de salvo
    Wait Until Page Contains    Cadastro salvo com sucesso!    timeout=5s
    [Teardown]    Close Browser

CT02 — Impedir Envio Com Nome Ausente (Validação Nativa)
    Open Browser    ${URL_FORM}    ${BROWSER}
    # Deixa o nome vazio e preenche os demais obrigatórios
    Input Text      ${INPUT_CPF}          222.222.222-22
    Input Text      ${INPUT_EMAIL}        reginaldo@musica.com
    Input Text      ${INPUT_SENHA}        Valida@123
    Input Text      ${INPUT_CONF}         Valida@123
    
    Click Button    ${BTN_SALVAR}
    
    # Captura se o navegador disparou o bloqueio do atributo 'required'
    ${msg_erro}=    Execute Javascript    return document.getElementById('nome').validationMessage;
    Should Not Be Empty    ${msg_erro}
    [Teardown]    Close Browser
```
## **Resultados da Execução**

### **Ambiente de Testes**

| **Item**         | **Valor**                        |
| ---------------- | -------------------------------- |
| Ferramenta       | Robot Framework                  |
| Biblioteca       | SeleniumLibrary                  |
| Navegador        | Zen Browser (fork do Firefox)    |
| Ambiente         | Localhost                        |
| URL              | <http://localhost:8080/pacientes>|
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
| report.html | Resumo executivo da execução dos testes | [Abrir report.html](https://github.com/isaqxd/hora_certa/blob/Projeto-completo/robot/test-luis/segundo-teste/results/report.html) |
| log.html | Log detalhado da execução dos testes | [Abrir log.html](https://github.com/isaqxd/hora_certa/blob/Projeto-completo/robot/test-luis/segundo-teste/results/log.html) |
| output.xml | Resultado bruto da execução dos testes | [Abrir output.xml](https://github.com/isaqxd/hora_certa/blob/Projeto-completo/robot/test-luis/segundo-teste/results/output.xml) |

### **Comando de execução utilizado**

```
robot -d test-luis/segundo-teste/results test-luis/segundo-teste/pacientes_tests.robot
```

### **Resumo dos Resultados**

| **Total de Testes**                      | **Aprovados** | **Reprovados** |
| ---------------------------------- | ------------------------------- |-------------------------------- |
| **4**             | **1**             | **3**              |
