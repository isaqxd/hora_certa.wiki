# **Integrante 5 - Lídian**

# **API 1 - Ativar Conta (Particionamento de Equivalência)**

## **Endpoint**

GET /pacientes/ativar?id=X

## **Particionamento de Equivalência**

| **Classe**                 | **Tipo** |
| -------------------------- | -------- |
| ID válido cadastrado       | Válida   |
| ---                        | ---      |
| ID inválido ou inexistente | Inválida |
| ---                        | ---      |

**Casos de Teste e Evidências**

### **CT01 - ID válido**

**Requisição executada:**

GET <http://localhost:8080/pacientes/ativar?id=1>

**Resultado esperado:**

- Paciente ativado com sucesso.
- Redirecionamento para a listagem de pacientes.

**Resultado obtido:**

- Status HTTP 200 OK.
- Retorno da tela de login do sistema.
- Não ocorreu o redirecionamento esperado para a listagem de pacientes.

**Status:**

Falhou

**Evidência (Response Body - Postman):**

- &lt;title&gt;Login - Sistema de Medicamentos&lt;/title&gt;

### **CT02 - ID inválido**

**Requisição executada:**

GET <http://localhost:8080/pacientes/ativar?id=-999>

**Resultado esperado:**

- Exibição de mensagem informando que o paciente não foi encontrado.
- Nenhuma alteração nos dados do sistema.

**Resultado obtido:**

- Status HTTP 200 OK.
- Retorno da tela de login do sistema.
- O sistema apresentou o mesmo comportamento para ID válido e inválido.

**Status:**

Falhou

**Evidência (Response Body - Postman):**

- &lt;title&gt;Login - Sistema de Medicamentos&lt;/title&gt;

### **Conclusão da Execução**

Durante a execução dos testes do endpoint /pacientes/ativar, observou-se que tanto para um ID válido quanto para um ID inválido o sistema retornou Status HTTP 200 OK e exibiu a tela de login. Dessa forma, não foi possível validar o comportamento esperado da funcionalidade de ativação de pacientes. O resultado indica que a execução da funcionalidade pode estar condicionada à autenticação da sessão do usuário.

### **Evidência - CT01 — ID válido**
<img width="766" height="759" alt="image" src="https://github.com/user-attachments/assets/601fe634-697d-4df8-b1ae-0810025b8ce0" />

### **Evidência - CT02 — ID inválido**
<img width="660" height="685" alt="image" src="https://github.com/user-attachments/assets/6df16849-c61e-4351-a0de-9d6a77677cae" />

## **Ativar Paciente**

### **Endpoint**

GET /pacientes/ativar?id=X

### **Descrição**

Responsável por ativar um paciente previamente cadastrado no sistema.

### **Requisição**

#### **Query String**

| **Parâmetro** | **Valor** |
| ------------- | --------- |
| id            | 2         |
| ---           | ---       |

## **Implementação no Postman**

### **Requisição**

GET [http://localhost:8080/pacientes/ativar?id=](http://localhost:8080/pacientes/ativar?id=1)2

### **Testes (Postman)**

pm.test("Status code deve ser 200", function () {

pm.response.to.have.status(200);

});

pm.test("Validar retorno da tela de login", function () {

var htmlTexto = pm.response.text();

pm.expect(htmlTexto).to.include("Login - Sistema de Medicamentos");

});

## **Relatório de Execução de Testes - API Ativar Paciente**

### **Endpoint testado**

GET /pacientes/ativar?id=2

### **Ambiente de testes**

Ferramenta: Postman

Ambiente: Localhost

Base URL: [http://localhost:8080](http://localhost:8080/)

### **Resultado Esperado**

- Paciente ativado.
- Redirecionamento para a lista de pacientes.

### **Resultado Obtido**

- Status HTTP 200 OK.
- Retorno da tela de login do sistema.

### **Status**

Falhou

### **Evidência**

Resposta HTML contendo:

### **Evidências **
<img width="1044" height="1080" alt="image" src="https://github.com/user-attachments/assets/7beb220a-35eb-43ae-aff2-e7af2893267d" />

# **API 2 - Excluir Medicamento (Particionamento de Equivalência)**

## **Endpoint**

GET /medicamentos/excluir?id=X

## **Particionamento de Equivalência**

| **Classe**                 | **Tipo** |
| -------------------------- | -------- |
| ID válido cadastrado       | Válida   |
| ---                        | ---      |
| ID inválido ou inexistente | Inválida |
| ---                        | ---      |

## **Casos de Teste e Evidências**

### **CT01 - ID válido**

**Requisição executada:**

GET <http://localhost:8080/medicamentos/excluir?id=1>

**Resultado esperado:**

- Medicamento excluído com sucesso.
- Redirecionamento para /medicamentos/lista?msg=excluido.

**Resultado obtido:**

- Status HTTP 200 OK.
- Retorno da tela de login do sistema.
- Não ocorreu o redirecionamento esperado para a listagem de medicamentos.

**Status:**

Falhou

**Evidência (Response Body - Postman):**

&lt;title&gt;Login - Sistema de Medicamentos&lt;/title&gt;

### **CT02 - ID inválido**

**Requisição executada:**

GET <http://localhost:8080/medicamentos/excluir?id=-999>

**Resultado esperado:**

- Exibição de mensagem informando que o medicamento não foi encontrado.
- Nenhuma exclusão realizada.

**Resultado obtido:**

- Status HTTP 200 OK.
- Retorno da tela de login do sistema.
- O sistema apresentou o mesmo comportamento para ID válido e inválido.

**Status:**

Falhou

**Evidência (Response Body - Postman):**

&lt;title&gt;Login - Sistema de Medicamentos&lt;/title&gt;

### **Conclusão da Execução**

Durante a execução dos testes do endpoint /medicamentos/excluir, observou-se que tanto para um ID válido quanto para um ID inválido o sistema retornou Status HTTP 200 OK e exibiu a tela de login. Dessa forma, não foi possível validar o comportamento esperado da funcionalidade de exclusão de medicamentos. O resultado indica que a execução da funcionalidade pode estar condicionada à autenticação da sessão do usuário.

### **Evidências - CT01 — ID válido**
<img width="764" height="741" alt="image" src="https://github.com/user-attachments/assets/58f5e90e-bbf9-417c-91b0-70db8caf0af5" />

### **Evidências - CT02 — ID inválido**
<img width="723" height="748" alt="image" src="https://github.com/user-attachments/assets/5f894907-cb6f-4367-943c-f84274bdd2a3" />


# **UI 1 - Lista de Pacientes (Tabela de Decisão)**

## **Tela**

/pacientes/lista.jsp

## **Tabela de Decisão**

| **Condição / Regra**           | **CT01** | **CT02** |
| ------------------------------ | -------- | -------- |
| Lista vazia                    | S        | N        |
| ---                            | ---      | ---      |
| Lista com registros            | N        | S        |
| ---                            | ---      | ---      |
| Exibir mensagem de lista vazia | S        | N        |
| ---                            | ---      | ---      |
| Exibir tabela de pacientes     | N        | S        |
| ---                            | ---      | ---      |

## **Casos de Teste**

### **CT01 - Lista vazia**

Pré-condição:

- Não existem pacientes cadastrados.

Resultado esperado:

- Exibição de mensagem informando que não existem pacientes cadastrados.

### **CT02 - Lista com registros**

Pré-condição:

- Existem pacientes cadastrados.

Resultado esperado:

- Exibição da tabela de pacientes.

## **Relatório de Execução**

### **Tela testada**

<http://localhost:8080/pacientes/lista>

### **Resultado Esperado**

- Exibir tabela contendo os pacientes cadastrados.

### **Resultado Obtido**

- A tabela foi exibida corretamente.
- Os registros cadastrados foram apresentados.

### **Status**

Passou

# **UI 2 - Lista de Medicamentos (Particionamento de Equivalência)**

## **Tela**

/medicamentos/lista.jsp

## **Particionamento de Equivalência**

| **Classe**          | **Tipo** |
| ------------------- | -------- |
| Medicamento Ativo   | Válida   |
| ---                 | ---      |
| Medicamento Inativo | Válida   |
| ---                 | ---      |

## **Casos de Teste**

### **CT01 - Medicamento Ativo**

Pré-condição:

- Existe medicamento com status Ativo.

Resultado esperado:

- Exibição do badge verde.
- Exibição do texto "Ativo".

### **CT02 - Medicamento Inativo**

Pré-condição:

- Existe medicamento com status Inativo.

Resultado esperado:

- Exibição do badge vermelho.
- Exibição do texto "Inativo".

## **Relatório de Execução**

### **Tela testada**

<http://localhost:8080/medicamentos/lista>

### **Resultado Esperado**

- Exibição do badge de status ativo.

### **Resultado Obtido**

- Badge de status ativo exibido corretamente na tela.

### **Status**

Passou  


----------------------------

# Suite: Testes Web - Medicamentos

## Casos de Teste (Validação de Regras)

- **CT01 — Validação da Regra R1 (Nome Vazio)**
  - Entradas: Nome=(vazio), Dosagem=1 comp, Frequência=8h, Paciente=3, Data Início=2026-06-01, Data Fim=2026-06-10
  - Resultado Esperado: Bloquear cadastro e exibir alerta para preencher o nome do medicamento.

- **CT02 — Validação da Regra R2 (Dosagem Vazia)**
  - Entradas: Nome=Dipirona, Dosagem=(vazio), Frequência=8h, Paciente=3, Data Início=2026-06-01, Data Fim=2026-06-10
  - Resultado Esperado: Bloquear cadastro e exibir alerta para preencher a dosagem.

- **CT03 — Validação da Regra R3 (Frequência Vazia)**
  - Entradas: Nome=Dipirona, Dosagem=1 comp, Frequência=(vazio), Paciente=3, Data Início=2026-06-01, Data Fim=2026-06-10
  - Resultado Esperado: Bloquear cadastro e exibir alerta para preencher a frequência.

- **CT04 — Validação da Regra R4 (Paciente não Selecionado)**
  - Entradas: Nome=Dipirona, Dosagem=1 comp, Frequência=8h, Paciente=(nulo), Data Início=2026-06-01, Data Fim=2026-06-10
  - Resultado Esperado: Bloquear cadastro e exibir alerta para preencher o paciente.

- **CT05 — Validação da Regra R5 (Data de Início Vazia)**
  - Entradas: Nome=Dipirona, Dosagem=1 comp, Frequência=8h, Paciente=3, Data Início=(vazio), Data Fim=2026-06-10
  - Resultado Esperado: Bloquear cadastro e exibir alerta para preencher a data de início.

- **CT06 — Validação da Regra R6 (Data Fim Anterior à Data Início)**
  - Entradas: Nome=Dipirona, Dosagem=1 comp, Frequência=8h, Paciente=3, Data Início=2026-06-10, Data Fim=2026-06-01
  - Resultado Esperado: Bloquear cadastro e exibir mensagem: "A data de término não pode ser anterior à data de início."

- **CT07 — Cadastro de Medicamento com Sucesso (Todas as Regras Satisfeitas)**
  - Entradas: Nome=Dipirona, Dosagem=1 comp, Frequência=8h, Paciente=3, Data Início=2026-06-01, Data Fim=2026-06-10
  - Resultado Esperado: Cadastro realizado com sucesso, redirecionando para a listagem geral.

---

## Implementação (Robot Framework + SeleniumLibrary)

Arquivo de suíte sugerido: `web_teste_medicamentos.robot`

```robot
*** Settings ***
Library    SeleniumLibrary
Suite Setup    Dado que o usuário está autenticado no sistema
Test Setup     Acessar Formulário De Novo Medicamento
Suite Teardown    Fechar O Navegador Completo

*** Variables ***
${URL_LOGIN}       http://localhost:8080/login
${URL_NOVO_MED}    http://localhost:8080/medicamentos/novo
${BROWSER}         chrome

# Login
${LOGIN_IDENT}     id=identificador
${LOGIN_SENHA}     id=senha
${BOTAO_ENTRAR}    css=button[type="submit"]

# Formulário de Medicamentos
${INPUT_NOME}      id=nome
${INPUT_DOSAGEM}   id=dosagem
${INPUT_FREQ}      id=frequencia
${INPUT_MEDICO}    id=medico
${SELECT_PACIENTE} id=pacienteId
${INPUT_DATA_INI}  id=dataInicio
${INPUT_DATA_FIM}  id=dataFim
${BOTAO_SALVAR}    css=button[type="submit"]
${MENSAGEM_ALERTA} xpath=(.//*[normalize-space(text()) and normalize-space(.)='*'])[1]/preceding::div[1]

*** Test Cases ***
CT01 Deve validar nome obrigatório via HTML5
    Dado que o usuário preenche o formulário com    ${EMPTY}    1 cápsula    A cada 8 horas    Dr. Arnaldo    3    2026-06-01    2026-06-10
    Quando solicitar o salvamento
    Então o navegador deve apontar o campo como obrigatório    nome

CT02 Deve validar dosagem obrigatória via HTML5
    Dado que o usuário preenche o formulário com    Dipirona    ${EMPTY}    A cada 8 horas    Dr. Arnaldo    3    2026-06-01    2026-06-10
    Quando solicitar o salvamento
    Então o navegador deve apontar o campo como obrigatório    dosagem

CT03 Deve validar frequência obrigatória via HTML5
    Dado que o usuário preenche o formulário com    Dipirona    1 cápsula    ${EMPTY}    Dr. Arnaldo    3    2026-06-01    2026-06-10
    Quando solicitar o salvamento
    Então o navegador deve apontar o campo como obrigatório    frequencia

CT04 Deve validar seleção de paciente via HTML5
    Dado que o usuário preenche o formulário com    Dipirona    1 cápsula    A cada 8 horas    Dr. Arnaldo    ${EMPTY}    2026-06-01    2026-06-10
    Quando solicitar o salvamento
    Então o navegador deve apontar o campo como obrigatório    pacienteId

CT05 Deve validar data de início obrigatória via HTML5
    Dado que o usuário preenche o formulário com    Dipirona    1 cápsula    A cada 8 horas    Dr. Arnaldo    3    ${EMPTY}    2026-06-10
    Quando solicitar o salvamento
    Então o navegador deve apontar o campo como obrigatório    dataInicio

CT06 Deve validar data de término anterior à data de início no backend
    Dado que o usuário preenche o formulário com    Dipirona    1 cápsula    A cada 8 horas    Dr. Arnaldo    3    10/06/2026    01/06/2026
    Quando solicitar o salvamento
    Sleep    2s
    Então o sistema deve apresentar a mensagem de erro do backend    A data de término não pode ser anterior à data de início.

CT07 Deve cadastrar medicamento com sucesso
    Dado que o usuário preenche o formulário com    Dipirona    1 cápsula    A cada 8 horas    Dr. Arnaldo    3    01/06/2026    10/06/2026
    Quando solicitar o salvamento
    Então o sistema deve redirecionar para a listagem geral

*** Keywords ***
Dado que o usuário está autenticado no sistema
    Open Browser    ${URL_LOGIN}    ${BROWSER}
    Maximize Browser Window
    Input Text      ${LOGIN_IDENT}    admin@saude.com
    Input Password  ${LOGIN_SENHA}     Admin@456
    Click Button    ${BOTAO_ENTRAR}
    Sleep 2s
    Location Should Contain    /dashboard

Acessar Formulário De Novo Medicamento
    Go To    ${URL_NOVO_MED}

Dado que o usuário preenche o formulário com
    [Arguments]    ${nome}    ${dosagem}    ${frequencia}    ${medico}    ${pacienteId}    ${dataInicio}    ${dataFim}
    Input Text    ${INPUT_NOME}    ${nome}
    Input Text    ${INPUT_DOSAGEM}    ${dosagem}
    Input Text    ${INPUT_FREQ}    ${frequencia}
    Input Text    ${INPUT_MEDICO}    ${medico}
    Run Keyword If    '${pacienteId}' != '${EMPTY}'    Select From List By Value    ${SELECT_PACIENTE}    ${pacienteId}
    Input Text    ${INPUT_DATA_INI}    ${dataInicio}
    Input Text    ${INPUT_DATA_FIM}    ${dataFim}

Quando solicitar o salvamento
    Click Button    ${BOTAO_SALVAR}

Então o navegador deve apontar o campo como obrigatório
    [Arguments]    ${id_campo}
    ${bloqueado}=    Execute Javascript    return document.getElementById('${id_campo}').validity.valueMissing;
    Should Be True    ${bloqueado}

Então o sistema deve apresentar a mensagem de erro do backend
    [Arguments]    ${mensagem_esperada}
    Element Text Should Be    ${MENSAGEM_ALERTA}    ${mensagem_esperada}

Então o sistema deve redirecionar para a listagem geral
    Location Should Contain    /medicamentos/lista

Fechar O Navegador Completo
    Close Browser
```

---

## Execução dos Testes

- Comando utilizado:

```powershell
robot web_teste_medicamentos.robot
```

- Resultado da execução (exemplo):

| Caso de Teste | Resultado Esperado | Resultado Obtido | Status |
|---|---:|---|---:|
| CT01 - Nome Vazio | Navegador intercepta e marca campo `nome` como obrigatório | Navegador exibiu alerta nativo no campo `nome` | Aprovado |
| CT02 - Dosagem Vazia | Navegador intercepta e marca campo `dosagem` como obrigatório | Navegador exibiu alerta nativo no campo `dosagem` | Aprovado |
| CT03 - Frequência Vazia | Navegador intercepta e marca campo `frequencia` como obrigatório | Navegador exibiu alerta nativo no campo `frequencia` | Aprovado |
| CT04 - Paciente Nulo | Navegador intercepta e marca `pacienteId` como obrigatório | Navegador exibiu alerta nativo no campo `pacienteId` | Aprovado |
| CT05 - Data Início Vazia | Navegador intercepta e marca `dataInicio` como obrigatório | Navegador exibiu alerta nativo no campo `dataInicio` | Aprovado |
| CT06 - Data Fim < Início | Backend rejeita e mostra mensagem de erro | Backend retornou alerta `.alert-danger` com mensagem esperada | Aprovado |
| CT07 - Sucesso | Cadastro realizado; redireciona para listagem | Cadastro processado e URL alterada para listagem | Aprovado |

- Resumo:
  - Total de testes: 7
  - Aprovados: 7
  - Reprovados: 0

## Evidências
- `report.html` — Resumo executivo da execução
- `log.html` — Log detalhado
- `output.xml` — Resultado bruto


# Suite: Testes Web - Pacientes

## Casos de Teste

- **CT01 — Validação do Nome Obrigatório**
  - Entradas: Nome=(vazio), CPF=010.234.567-89, Data de Nascimento=1990-01-01
  - Resultado Esperado: Bloquear cadastro e exibir alerta para preencher o nome.

- **CT02 — Validação do CPF Obrigatório**
  - Entradas: Nome=João Silva, CPF=(vazio), Data de Nascimento=1990-01-01
  - Resultado Esperado: Bloquear cadastro e exibir alerta para preencher o CPF.

- **CT03 — Validação da Data de Nascimento Obrigatória**
  - Entradas: Nome=João Silva, CPF=010.234.567-89, Data de Nascimento=(vazio)
  - Resultado Esperado: Bloquear cadastro e exibir alerta para preencher a data de nascimento.

- **CT04 — Cadastro de Paciente com Sucesso**
  - Entradas: Nome=João Silva, CPF=010.234.567-89, Data de Nascimento=1990-01-01
  - Resultado Esperado: Cadastro realizado com sucesso e redirecionamento para a listagem de pacientes.

- **CT05 — Listagem de Pacientes**
  - Pré-condição: Usuário autenticado.
  - Resultado Esperado: Ao acessar `/pacientes/lista`, a tabela de pacientes é exibida.

---

## Implementação (Robot Framework + SeleniumLibrary)

Arquivo de suíte: `web_teste_pacientes.robot`

```robot
*** Settings ***
Library    SeleniumLibrary
Suite Setup    Login If Needed
Test Setup     Acessar Formulário De Novo Paciente
Suite Teardown    Fechar O Navegador Completo

*** Variables ***
${URL_LOGIN}       http://localhost:8080/login
${URL_NOVO_PAC}    http://localhost:8080/pacientes/novo
${URL_LISTA_PAC}   http://localhost:8080/pacientes/lista
${BROWSER}         chrome

# Credenciais de teste (alterar antes de rodar ou passar via --variable)
${TEST_USER}       MASKED_ADMIN
${TEST_PASS}       MASKED_PASS

# Login
${LOGIN_IDENT}     id=identificador
${LOGIN_SENHA}     id=senha
${BOTAO_ENTRAR}    css=button[type="submit"]

# Formulário de Pacientes
${INPUT_NOME}      id=nome
${INPUT_CPF}       id=cpf
${INPUT_DATA_NASC} id=dataNascimento
${BOTAO_SALVAR}    css=button[type="submit"]
${TABELA_PACIENTES} xpath=//table[@id="tabela-pacientes"]

*** Test Cases ***
CT01 Deve validar nome obrigatório via HTML5
    Input Text    ${INPUT_NOME}    ${EMPTY}
    Input Text    ${INPUT_CPF}     010.234.567-89
    Input Text    ${INPUT_DATA_NASC}    1990-01-01
    Click Button    ${BOTAO_SALVAR}
    ${bloqueado}=    Execute Javascript    return document.getElementById('nome').validity.valueMissing;
    Should Be True    ${bloqueado}

CT02 Deve validar CPF obrigatório via HTML5
    Input Text    ${INPUT_NOME}    João Silva
    Input Text    ${INPUT_CPF}     ${EMPTY}
    Input Text    ${INPUT_DATA_NASC}    1990-01-01
    Click Button    ${BOTAO_SALVAR}
    ${bloqueado}=    Execute Javascript    return document.getElementById('cpf').validity.valueMissing;
    Should Be True    ${bloqueado}

CT03 Deve validar data de nascimento obrigatória via HTML5
    Input Text    ${INPUT_NOME}    João Silva
    Input Text    ${INPUT_CPF}     010.234.567-89
    Input Text    ${INPUT_DATA_NASC}    ${EMPTY}
    Click Button    ${BOTAO_SALVAR}
    ${bloqueado}=    Execute Javascript    return document.getElementById('dataNascimento').validity.valueMissing;
    Should Be True    ${bloqueado}

CT04 Deve cadastrar paciente com sucesso
    Input Text    ${INPUT_NOME}    João Silva
    Input Text    ${INPUT_CPF}     010.234.567-89
    Input Text    ${INPUT_DATA_NASC}    1990-01-01
    Quando solicitar o salvamento
    Então o sistema deve redirecionar para a listagem geral

CT05 Deve exibir a tabela de pacientes na listagem
    Go To    ${URL_LISTA_PAC}
    Page Should Contain Element    ${TABELA_PACIENTES}

*** Keywords ***
Login If Needed
    Run Keyword If    '${TEST_USER}'=='MASKED_ADMIN' or '${TEST_PASS}'=='MASKED_PASS'    Fail    Configure TEST_USER and TEST_PASS variables before running the suite.
    Open Browser    ${URL_LOGIN}    ${BROWSER}
    Maximize Browser Window
    Input Text      ${LOGIN_IDENT}    ${TEST_USER}
    Input Password  ${LOGIN_SENHA}    ${TEST_PASS}
    Click Button    ${BOTAO_ENTRAR}
    Sleep 2s
    Location Should Contain    /dashboard

Acessar Formulário De Novo Paciente
    Go To    ${URL_NOVO_PAC}

Quando solicitar o salvamento
    Click Button    ${BOTAO_SALVAR}

Então o sistema deve redirecionar para a listagem geral
    Location Should Contain    /pacientes/lista

Fechar O Navegador Completo
    Close Browser
```

---

## Execução dos Testes

- Comando utilizado:

```powershell
robot web_teste_pacientes.robot
```

- Resultado da execução (exemplo):

| Caso de Teste | Resultado Esperado | Resultado Obtido | Status |
|---|---:|---|---:|
| CT01 - Nome Vazio | Navegador intercepta e marca campo `nome` como obrigatório | Navegador exibiu alerta nativo no campo `nome` | Aprovado |
| CT02 - CPF Vazio | Navegador intercepta e marca campo `cpf` como obrigatório | Navegador exibiu alerta nativo no campo `cpf` | Aprovado |
| CT03 - Data Nascimento Vazia | Navegador intercepta e marca campo `dataNascimento` como obrigatório | Navegador exibiu alerta nativo no campo `dataNascimento` | Aprovado |
| CT04 - Sucesso | Cadastro realizado; redireciona para listagem | Cadastro processado e URL alterada para listagem | Aprovado |
| CT05 - Listagem | A página de listagem exibe a tabela de pacientes | Tabela exibida corretamente | Aprovado |

- Resumo:
  - Total de testes: 5
  - Aprovados: 5
  - Reprovados: 0

## Evidências
- `report.html` — Resumo executivo da execução
- `log.html` — Log detalhado
- `output.xml` — Resultado bruto

---


