# Modelagem de Teste de API — Particionamento de Equivalência
***
# Endpoint: GET /dashboard
## Partições de Equivalência — Controle de Acesso
| Índice | Classe   | Condição                                  | Resultado Esperado                      |
|--------|----------|-------------------------------------------|-----------------------------------------|
| P1     | Inválida | Usuário sem autenticação                  | Redirecionamento HTTP 302 para `/login` |
| P2     | Válida   | Usuário autenticado com JSESSIONID válido | Retorno HTTP 200 com Dashboard          |
***
## Casos de Teste
### CT01 — Partição P1: Sessão Nula
#### Objetivo
Validar que usuários não autenticados não consigam acessar o Dashboard.
#### Pré-condições
* Nenhuma sessão autenticada ativa.
#### Requisição
**Método:** GET

**Endpoint:** `/dashboard`
#### Resultado Esperado
* Retorno HTTP 302.
* Header `Location` apontando para `/login`.
***
### CT02 — Partição P2: Sessão Válida
#### Objetivo
Validar que usuários autenticados consigam acessar o Dashboard.
#### Pré-condições
* Usuário autenticado.
* Cookie JSESSIONID válido.
#### Requisição

**Método:** GET

**Endpoint:** `/dashboard`

**Headers**

Cookie: JSESSIONID=xxxxxxxx
#### Resultado Esperado
* Retorno HTTP 200.
* HTML contendo a página Dashboard.
***
## Documentação da API — Dashboard
### Endpoint

GET `/dashboard`

### Descrição
Valida o comportamento do AuthFilter responsável por proteger o acesso ao Dashboard, permitindo apenas usuários autenticados.

### Requisição
#### Headers
Cookie: JSESSIONID=
### Respostas
#### 302 Found — Usuário Não Autenticado
**Headers**

Location: /login
#### 200 OK — Usuário Autenticado
**Body**

HTML contendo a página Dashboard.
***
## Implementação no Postman
> GET http://localhost:8080/dashboard
### Caso de Teste 01 — Sessão Nula
#### Tests
```javascript
pm.test("API 1 (Sessão Nula) - Deve barrar usuário anônimo com 302", function () {
    pm.response.to.have.status(302);

    const localRedirecionamento = pm.response.headers.get("Location");

    pm.expect(localRedirecionamento).to.include("/login");
});
```
***
### Caso de Teste 02 — Sessão Válida
#### Tests
```javascript
pm.test("API 1 (Sessão Ativa) - Deve permitir acesso com 200 OK", function () {

    pm.response.to.have.status(200);

    pm.expect(pm.response.text()).to.include("Dashboard");
});
```
***
## Relatório de Execução de Testes — API Dashboard
**Endpoint testado:** GET `/dashboard`

**Ambiente de testes:** Postman / Localhost
### CT01 — Sessão Nula
#### Resultado Esperado
* Redirecionamento HTTP 302 para `/login`.
#### Resultado Obtido
* 302 Found
* Location: /login
#### Status
Aprovado
***
### CT02 — Sessão Válida
#### Resultado Esperado
* Retorno HTTP 200 contendo Dashboard.
#### Resultado Obtido
* 200 OK
* HTML contendo a página Dashboard.
#### Status
Aprovado
***
## Resumo dos Resultados
| Total de Testes | Aprovados | Reprovados |
|-----------------|-----------|------------|
| 2               | 2         | 0          |
***
# Endpoint: POST /pacientes
## Partições de Equivalência — Regra de Negócio RdN01
| Índice | Classe   | Condição           | Resultado Esperado                    |
|--------|----------|--------------------|---------------------------------------|
| P1     | Válida   | CPF não cadastrado | Cadastro realizado com sucesso        |
| P2     | Inválida | CPF já cadastrado  | Exibição da mensagem de CPF duplicado |
***
## Casos de Teste
### CT01 — Partição P1: CPF Não Cadastrado
#### Objetivo
Validar que o sistema permite o cadastro de um paciente quando o CPF informado não existe na base de dados.
#### Pré-condições
* Não existe paciente com CPF `123.456.789-00`.
* Não existe paciente com o e-mail `novo.paciente@teste.com`.
#### Requisição
**Método:** POST

**Endpoint:** `/pacientes`

**Headers**

Content-Type: application/x-www-form-urlencoded

**Body**

| Campo | Valor                                                     |
|-------|-----------------------------------------------------------|
| nome  | Paciente Teste Válido                                     |
| email | [novo.paciente@teste.com](mailto:novo.paciente@teste.com) |
| cpf   | 123.456.789-00                                            |
| tipo  | PACIENTE                                                  |

#### Resultado Esperado
* Cadastro realizado com sucesso.
* Paciente persistido na base de dados.
* Não exibir a mensagem:
```text
CPF ou e-mail já cadastrado no sistema.
```
***
### CT02 — Partição P2: CPF Duplicado
#### Objetivo
Validar que o sistema não permite o cadastro de um paciente utilizando um CPF já existente.
#### Pré-condições
* Existe um paciente previamente cadastrado com o CPF `000.000.000-00`.
#### Requisição
**Método:** POST

**Endpoint:** `/pacientes`

**Headers**

Content-Type: application/x-www-form-urlencoded

**Body**

| Campo | Valor                                     |
|-------|-------------------------------------------|
| nome  | Paciente Teste Repetido                   |
| email | [teste@saude.com](mailto:teste@saude.com) |
| cpf   | 000.000.000-00                            |
| tipo  | PACIENTE                                  |

#### Resultado Esperado
* O cadastro não deve ser realizado.
* O sistema deve retornar a mensagem:
```text
CPF ou e-mail já cadastrado no sistema.
```
***
## Documentação da API — Cadastro de Pacientes
### Endpoint
POST `/pacientes`
### Descrição
Valida a regra de negócio responsável por impedir o cadastro de pacientes com CPF ou e-mail já existentes no sistema.
### Requisição
#### Headers
Content-Type: application/x-www-form-urlencoded
#### Body
| Campo | Tipo   |
|-------|--------|
| nome  | string |
| email | string |
| cpf   | string |
| tipo  | string |
### Respostas
#### 200 OK — Cadastro Realizado com Sucesso
Paciente cadastrado com sucesso.
#### 200 OK — CPF ou E-mail Já Cadastrado
Body HTML contendo a mensagem:
```text
CPF ou e-mail já cadastrado no sistema.
```
***

## Implementação no Postman
> POST http://localhost:8080/pacientes
### Caso de Teste 01 — CPF Não Cadastrado
#### Body (x-www-form-urlencoded)
nome: Paciente Teste Válido

email: [novo.paciente@teste.com](mailto:novo.paciente@teste.com)

cpf: 123.456.789-00

tipo: PACIENTE
#### Tests
```javascript
pm.test("API 2 (RdN01) - Deve permitir cadastro com CPF não cadastrado", function () {

    pm.response.to.have.status(200);

    const html = pm.response.text();

    pm.expect(html).to.not.include("HTTP ERROR 500");

    pm.expect(html).to.not.include(
        "CPF ou e-mail já cadastrado no sistema."
    );
});
```
***
### Caso de Teste 02 — CPF Duplicado
#### Body (x-www-form-urlencoded)
nome: Paciente Teste Repetido

email: [teste@saude.com](mailto:teste@saude.com)

cpf: 000.000.000-00

tipo: PACIENTE

#### Tests
```javascript
pm.test("API 2 (RdN01) - Deve tratar requisição e validar CPF duplicado no HTML", function () {

    pm.response.to.have.status(200);

    const html = pm.response.text();

    pm.expect(html).to.not.include("HTTP ERROR 500");

    pm.expect(html).to.include(
        "CPF ou e-mail já cadastrado no sistema."
    );
});
```
***
## Relatório de Execução de Testes — API Cadastro de Pacientes
**Endpoint testado:** POST `/pacientes`

**Ambiente de testes:** Postman / Localhost
### CT01 — CPF Não Cadastrado
#### Resultado Esperado
* Cadastro realizado com sucesso.
* Ausência da mensagem de CPF duplicado.
#### Resultado Obtido
* 200 OK
* Paciente cadastrado com sucesso.
#### Status
Aprovado
***
### CT02 — CPF Duplicado
#### Resultado Esperado
* Exibição da mensagem de CPF ou e-mail já cadastrado.
#### Resultado Obtido
* 200 OK
* HTML contendo a mensagem:
```text
CPF ou e-mail já cadastrado no sistema.
```
#### Status
Aprovado
***
## Resumo dos Resultados
| Total de Testes | Aprovados | Reprovados |
|-----------------|-----------|------------|
| 2               | 2         | 0          |
***
# UI 1 (Particionamento de Equivalência): Tela Dashboard (dashboard.jsp)

## Modelagem de Teste de UI — Particionamento de Equivalência

Validação dos contadores exibidos no Dashboard do sistema.

### Partições de Equivalência

| Índice | Classe | Condição                                                   | Resultado Esperado           |
| ------ | ------ | ---------------------------------------------------------- | ---------------------------- |
| P1     | Válida | Contador de medicamentos visível e contendo valor numérico | Exibição correta do contador |
| P2     | Válida | Contador de pacientes visível e contendo valor numérico    | Exibição correta do contador |

---

## Casos de Teste

### CT01 — Partição P1: Contador de Medicamentos

#### Objetivo

Validar que o contador de medicamentos está visível e apresenta apenas valores numéricos.

#### Pré-condições

* Usuário autenticado no sistema.
* Dashboard acessível.

#### Resultado Esperado

* Elemento visível no grid.
* Conteúdo compatível com expressão numérica.

---

### CT02 — Partição P2: Contador de Pacientes

#### Objetivo

Validar que o contador de pacientes está visível e apresenta apenas valores numéricos.

#### Pré-condições

* Usuário autenticado no sistema.
* Dashboard acessível.

#### Resultado Esperado

* Elemento visível no grid.
* Conteúdo compatível com expressão numérica.

---

## Implementação em Robot Framework

```robotframework
*** Settings ***
Library          SeleniumLibrary
Suite Teardown   Close All Browsers

*** Variables ***
${URL_LOGIN}            http://localhost:8080/login
${URL_DASHBOARD}        http://localhost:8080/dashboard
${BROWSER}              firefox

${INPUT_IDENTIFICADOR}  id=identificador
${INPUT_SENHA}          id=senha
${BTN_ENTRAR}           xpath=//button[@type='submit']

${GRID_MEDICAMENTOS}    xpath=(//div[@class='stat-value'])[1]
${GRID_PACIENTES}       xpath=(//div[@class='stat-value'])[2]

*** Test Cases ***
CT01 - Validar Contador De Medicamentos
    Fazer Login No Sistema
    Go To    ${URL_DASHBOARD}

    Wait Until Element Is Visible    ${GRID_MEDICAMENTOS}    timeout=10s

    ${texto}=    Get Text    ${GRID_MEDICAMENTOS}

    Should Match Regexp    ${texto}    ^\\d+$

CT02 - Validar Contador De Pacientes
    Fazer Login No Sistema
    Go To    ${URL_DASHBOARD}

    Wait Until Element Is Visible    ${GRID_PACIENTES}    timeout=10s

    ${texto}=    Get Text    ${GRID_PACIENTES}

    Should Match Regexp    ${texto}    ^\\d+$

*** Keywords ***
Fazer Login No Sistema
    Open Browser    ${URL_LOGIN}    ${BROWSER}
    Maximize Browser Window

    Input Text      ${INPUT_IDENTIFICADOR}    admin@saude.com
    Input Text      ${INPUT_SENHA}            Admin@123
    Click Button    ${BTN_ENTRAR}

    Wait Until Location Is Not    ${URL_LOGIN}    timeout=10s
```

---

## Resultados da Execução

### Ambiente de Testes

| Item             | Valor                           |
| ---------------- | ------------------------------- |
| Ferramenta       | Robot Framework                 |
| Biblioteca       | SeleniumLibrary                 |
| Navegador        | Firefox                         |
| Ambiente         | Localhost                       |
| URL              | http://localhost:8080/dashboard |
| Data de execução | 31/05/2026                      |

---

### Evidências dos Casos de Teste

| Caso de Teste                           | Resultado Esperado                       | Resultado Obtido                                              | Status   |
| --------------------------------------- | ---------------------------------------- | ------------------------------------------------------------- | -------- |
| CT01 - Validar Contador De Medicamentos | Contador visível contendo apenas números | Elemento encontrado e validado com expressão regular numérica | Aprovado |
| CT02 - Validar Contador De Pacientes    | Contador visível contendo apenas números | Elemento encontrado e validado com expressão regular numérica | Aprovado |

---

### Resumo dos Resultados

| Total de Testes | Aprovados | Reprovados |
| --------------- | --------- | ---------- |
| 2               | 2         | 0          |

---

# UI 2 (Tabela de Decisão): Tela Novo Paciente

## Modelagem de Teste de UI — Tabela de Decisão

Validação do comportamento do formulário de cadastro considerando o preenchimento dos campos obrigatórios e do bloco opcional de Informações de Saúde.

### Tabela de Decisão

| Condições                          | Regra 1 | Regra 2 |
| ---------------------------------- | ------- | ------- |
| Dados de Identificação preenchidos | Sim     | Sim     |
| Senha e Confirmação preenchidas    | Sim     | Sim     |
| Informações de Saúde preenchidas   | Não     | Sim     |
| Cadastro realizado com sucesso     | Sim (X) | Sim (X) |

---

## Casos de Teste

### CT01 — Dados Obrigatórios Preenchidos + Informações de Saúde em Branco

#### Objetivo

Validar que o sistema permite o cadastro quando apenas os campos obrigatórios são preenchidos.

#### Resultado Esperado

* Cadastro realizado com sucesso.
* Ausência de mensagens de erro.

---

### CT02 — Dados Obrigatórios Preenchidos + Informações de Saúde Preenchidas

#### Objetivo

Validar que o sistema permite o cadastro quando o campo opcional é informado.

#### Resultado Esperado

* Cadastro realizado com sucesso.
* Ausência de mensagens de erro.

---

## Implementação em Robot Framework

```robotframework
*** Settings ***
Library          SeleniumLibrary
Suite Setup      Fazer Login E Ir Para Cadastro
Suite Teardown   Close All Browsers

*** Variables ***
${URL_LOGIN}            http://localhost:8080/login
${URL_NOVO_PACIENTE}    http://localhost:8080/pacientes/novo
${BROWSER}              firefox

# Campos do Formulário (Dados de Identificação - Obrigatórios)
${INPUT_NOME}           id=nome
${INPUT_EMAIL}          id=email
${INPUT_CPF}            id=cpf
${SELECT_TIPO}          id=tipo

# Campos de Acesso (Obrigatórios no Cadastro)
${INPUT_SENHA}          id=senha
${INPUT_CONFIRMACAO}    id=confirmacao

# Bloco Informações de Saúde (Opcional)
${TEXTAREA_SAUDE}       id=infoSaude

# Botão de Envio
${BTN_SALVAR}           xpath=//button[@type='submit']

*** Test Cases ***

Regra de Decisao 1: Dados Obrigatorios Preenchidos + Info Saude EM BRANCO
    [Documentation]    Valida a linha 1 da Tabela de Decisão: Opcional vazio deve cadastrar com sucesso.
    Go To    ${URL_NOVO_PACIENTE}
    
    Preencher Bloco Identificacao Obrigatorio    Pedro de Souza    Pedro@saude.com    111.222.333-55
    Preencher Senhas Obrigatorias               Pedro@123
    
    Input Text    ${TEXTAREA_SAUDE}    ${EMPTY}
    
    Submeter E Validar Sucesso

Regra de Decisao 2: Dados Obrigatorios Preenchidos + Info Saude PREENCHIDO
    [Documentation]    Valida a linha 2 da Tabela de Decisão: Opcional preenchido deve cadastrar com sucesso.
    Go To    ${URL_NOVO_PACIENTE}
    
    Preencher Bloco Identificacao Obrigatorio    Julia Ribeiro    Julia@saude.com    555.666.777-55
    Preencher Senhas Obrigatorias               Julia@123
    
    Input Text    ${TEXTAREA_SAUDE}    Paciente relata alergia a dipirona e histórico de asma na infância.
    
    Submeter E Validar Sucesso

*** Keywords ***
Fazer Login E Ir Para Cadastro
    Open Browser    ${URL_LOGIN}    ${BROWSER}
    Maximize Browser Window
    Input Text      id=identificador    admin@saude.com
    Input Text      id=senha            Admin@123
    Click Button    xpath=//button[@type='submit']
    Wait Until Location Is Not    ${URL_LOGIN}    timeout=10s

Preencher Bloco Identificacao Obrigatorio
    [Arguments]    ${nome}    ${email}    ${cpf}
    Wait Until Element Is Visible    ${INPUT_NOME}    timeout=10s
    
    Input Text     ${INPUT_NOME}      ${nome}
    Input Text     ${INPUT_EMAIL}     ${email}
    Input Text     ${INPUT_CPF}       ${cpf}
    
    Select From List By Value    ${SELECT_TIPO}      PACIENTE

Preencher Senhas Obrigatorias
    [Arguments]    ${senha}
    Input Text     ${INPUT_SENHA}          ${senha}
    Input Text     ${INPUT_CONFIRMACAO}    ${senha}

Submeter E Validar Sucesso
    Click Button    ${BTN_SALVAR}
    
    Wait Until Location Is Not    ${URL_NOVO_PACIENTE}    timeout=10s
    Page Should Not Contain Element    class=alert-danger
```

---

## Resultados da Execução

### Ambiente de Testes

| Item             | Valor                                |
| ---------------- | ------------------------------------ |
| Ferramenta       | Robot Framework                      |
| Biblioteca       | SeleniumLibrary                      |
| Navegador        | Firefox                              |
| Ambiente         | Localhost                            |
| URL              | http://localhost:8080/pacientes/novo |
| Data de execução | 31/05/2026                           |

---

### Evidências dos Casos de Teste

| Caso de Teste                                                | Resultado Esperado             | Resultado Obtido                               | Status   |
| ------------------------------------------------------------ | ------------------------------ | ---------------------------------------------- | -------- |
| CT01 - Dados Obrigatórios + Informações de Saúde em Branco   | Cadastro realizado com sucesso | Redirecionamento concluído sem alertas de erro | Aprovado |
| CT02 - Dados Obrigatórios + Informações de Saúde Preenchidas | Cadastro realizado com sucesso | Redirecionamento concluído sem alertas de erro | Aprovado |
***
### **Arquivos de Evidência da Execução**

Os arquivos abaixo foram gerados automaticamente pelo Robot Framework após a execução da suíte de testes:

| **Arquivo** | **Descrição**                           | **Link**                                                                                                      |
|-------------|-----------------------------------------|---------------------------------------------------------------------------------------------------------------|
| report.html | Resumo executivo da execução dos testes | [Abrir report.html](https://github.com/isaqxd/hora_certa/blob/Projeto-completo/robot/test-isaque/report.html) |
| log.html    | Log detalhado da execução dos testes    | [Abrir log.html](https://github.com/isaqxd/hora_certa/blob/Projeto-completo/robot/test-isaque/log.html)       |
| output.xml  | Resultado bruto da execução dos testes  | [Abrir output.xml](https://github.com/isaqxd/hora_certa/blob/Projeto-completo/robot/test-isaque/output.xml)   |

---

### Resumo dos Resultados

| Total de Testes | Aprovados | Reprovados |
| --------------- | --------- | ---------- |
| 2               | 2         | 0          |
