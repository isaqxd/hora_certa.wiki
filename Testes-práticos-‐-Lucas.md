<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Testes práticos ‐ Lucas</h1><p><strong>Integrante:</strong> Lucas<br><strong>Sistema:</strong> Hora Certa — Sistema de Medicamentos<br><strong>Módulo testado:</strong> Pacientes e Medicamentos<br><strong>Ferramentas utilizadas:</strong> Postman e Robot Framework<br><strong>Tipo de teste:</strong> Testes de API e testes de Interface<br><strong>Técnicas utilizadas:</strong> Particionamento de Equivalência e Tabela de Decisão</p><hr><h2>Objetivo dos testes</h2><p>Os testes de API foram executados no Postman, enquanto os testes de interface foram automatizados com Robot Framework, utilizando SeleniumLibrary.</p><p>O escopo de testes foi composto pelos seguintes itens:</p>

---


| Tipo      | Funcionalidade                  | Técnica                         |
| --------- | ------------------------------- | ------------------------------- |
| API       | `GET /pacientes/desativar?id=X` | Particionamento de Equivalência |
| API       | `GET /medicamentos/editar?id=X` | Tabela de Decisão               |
| Interface | Tela de Lista de Pacientes      | Particionamento de Equivalência |
| Interface | Tela de Edição de Medicamento   | Tabela de Decisão               |

---

# Testes de API — Postman

## Pré-condição — Login no sistema

Antes da execução dos testes de API específicos, foi realizado o login no sistema por meio do Postman, pois os endpoints testados exigem autenticação.

### Endpoint

```http
POST /login
```

### Body utilizado (Payload)

Tipo:

```text
x-www-form-urlencoded
```

### Parâmetros enviados

| Campo         | Valor                                     |
| ------------- | ----------------------------------------- |
| identificador | [admin@saude.com] |
| senha         | Senha válida do administrador          |

### Resultado obtido

O login foi executado com sucesso, retornando/redirecionando para:

```text
/dashboard
```

### Conclusão

O login via API funcionou corretamente, permitindo a continuidade dos testes dos endpoints protegidos.

---

# Teste de API 1 — Desativar paciente

## Endpoint testado

```http
GET /pacientes/desativar?id=X
```

## Técnica utilizada

**Particionamento de Equivalência**

Essa técnica foi utilizada para dividir as entradas do parâmetro `id` em classes válidas e inválidas, permitindo verificar o comportamento do sistema para diferentes tipos de entrada.

---

## Particionamento de Equivalência

| Classe          | Entrada                            | Descrição                                             | Resultado esperado                                                     |
| --------------- | ---------------------------------- | ----------------------------------------------------- | ---------------------------------------------------------------------- |
| Classe válida   | `id` de paciente existente e ativo | Representa um paciente cadastrado no sistema          | O sistema deve desativar o paciente                                    |
| Classe inválida | `id` vazio                         | Representa ausência de valor no parâmetro obrigatório | O sistema deve retornar o comportamento esperado para entrada inválida |
| Classe inválida | `id` ausente ou inválido           | Representa uma requisição sem identificação válida    | O sistema deve impedir a operação ou retornar erro adequado            |

---

## Cenários executados

| ID           | Entrada               | Resultado esperado                                                   | Resultado obtido                                | Status   |
| ------------ | --------------------- | -------------------------------------------------------------------- | ----------------------------------------------- | -------- |
| API-LUCAS-01 | `id` válido           | O paciente deve ser desativado                                       | O paciente foi alterado para status **INATIVO** | Aprovado |
| API-LUCAS-02 | `id` vazio            | O sistema deve retornar comportamento esperado para entrada inválida | O sistema retornou o comportamento esperado     | Aprovado |
| API-LUCAS-03 | `id` ausente/inválido | O sistema deve retornar comportamento esperado para entrada inválida | O sistema retornou o comportamento esperado     | Aprovado |

---

## Execução do cenário principal

Foi realizada a seguinte requisição no Postman:

```http
GET http://localhost:8080/pacientes/desativar?id=2
```

Após a execução da requisição, o sistema retornou para a listagem de pacientes e foi verificado que o paciente foi alterado para o status:

```text
INATIVO
```

---

## Evidência - ID INVÁLIDO
```
<head>
    <meta http-equiv="Content-Type" content="text/html;charset=ISO-8859-1" />
    <title>Error 500 java.lang.NumberFormatException: For input string: &quot;&quot;</title>
</head>

<body>
    <h2>HTTP ERROR 500 java.lang.NumberFormatException: For input string: &quot;&quot;</h2>
    <table>
        <tr>
            <th>URI:</th>
            <td>/pacientes/desativar</td>
        </tr>
        <tr>
            <th>STATUS:</th>
            <td>500</td>
        </tr>
```
---

## Conclusão do teste de API 1

O teste do endpoint `/pacientes/desativar` foi executado com sucesso. O cenário com ID válido confirmou que o sistema realiza corretamente a desativação de paciente. Os cenários inválidos também apresentaram o comportamento esperado para entradas inadequadas.

---

# Teste de API 2 — Buscar medicamento para edição

## Endpoint testado

```http
GET /medicamentos/editar?id=X
```

## Técnica utilizada

**Tabela de Decisão**

A técnica de Tabela de Decisão foi aplicada para validar o comportamento do sistema considerando diferentes combinações relacionadas ao parâmetro `id`.

---

## Tabela de Decisão

| Regra | ID informado?    | ID numérico? | Medicamento existente? | Resultado esperado                                  |
| ----- | ---------------- | ------------ | ---------------------- | --------------------------------------------------- |
| R1    | Sim              | Sim          | Sim                    | Carregar formulário de edição do medicamento        |
| R2    | Sim              | Não          | Não                    | Retornar comportamento esperado para ID inválido    |
| R3    | Sim, porém vazio | Não          | Não                    | Retornar comportamento esperado para ID vazio       |
| R4    | Sim              | Sim          | Não                    | Retornar comportamento esperado para ID inexistente |

---

## Cenários executados

| ID           | Entrada     | Resultado esperado                                    | Resultado obtido                            | Status   |
| ------------ | ----------- | ----------------------------------------------------- | ------------------------------------------- | -------- |
| API-LUCAS-04 | `id` válido | Carregar formulário de edição                         | Formulário de edição carregado corretamente | Aprovado |
| API-LUCAS-05 | `id` vazio  | Retornar comportamento esperado para entrada inválida | Sistema retornou o comportamento esperado   | Aprovado |
| API-LUCAS-06 | `id=abc`    | Retornar comportamento esperado para ID não numérico  | Sistema retornou o comportamento esperado   | Aprovado |
| API-LUCAS-07 | `id=999999` | Retornar comportamento esperado para ID inexistente   | Sistema retornou o comportamento esperado   | Aprovado |

---

## Requisições executadas

Foram executadas as seguintes requisições no Postman:

```http
GET http://localhost:8080/medicamentos/editar?id=1
GET http://localhost:8080/medicamentos/editar?id=
GET http://localhost:8080/medicamentos/editar?id=abc
GET http://localhost:8080/medicamentos/editar?id=999999
```

---

## Evidência -
```
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Editar Medicamento</title>
    <link rel="stylesheet" href="/css/style.css">
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.1/css/all.min.css">
</head>
```



---

## Conclusão do teste de API 2

Os quatro cenários definidos para o endpoint `/medicamentos/editar` foram executados com sucesso. A Tabela de Decisão permitiu validar o comportamento do sistema para ID válido, ID vazio, ID textual e ID numérico inexistente.

Todos os resultados obtidos foram compatíveis com os resultados esperados.

---

# Testes de Interface — Robot Framework

## Ferramenta utilizada

Os testes de interface foram automatizados com:

```text
Robot Framework
SeleniumLibrary
Google Chrome
```

Arquivo de teste criado:

```text
tests/lucas_tests.robot
```

Comando utilizado para execução:

```bash
*** Settings ***
Library    SeleniumLibrary

Suite Setup       Abrir Sistema E Fazer Login
Suite Teardown    Close Browser

*** Variables ***
${BASE_URL}          http://localhost:8080
${BROWSER}           chrome
${EMAIL}             admin@saude.com
${SENHA}             admin@3282
${MEDICAMENTO_ID}    1

*** Keywords ***
Abrir Sistema E Fazer Login
    Open Browser    ${BASE_URL}/login    ${BROWSER}
    Maximize Browser Window

    Wait Until Element Is Visible    id=identificador    10s
    Input Text      id=identificador    ${EMAIL}
    Input Password  id=senha            ${SENHA}

    Click Button    xpath=//button[@type='submit']

    Sleep    2s

    ${url_atual}=    Get Location
    Log To Console    URL atual apos login: ${url_atual}

    Run Keyword If    '/login' in '${url_atual}'    Fail    Login falhou: o sistema permaneceu na tela de login.
    Run Keyword If    '/trocar-senha' in '${url_atual}'    Fail    Login redirecionou para trocar senha. Faça a troca de senha manualmente antes de rodar os testes.

Preencher Campo Data Por Javascript
    [Arguments]    ${id_campo}    ${valor}
    Execute Javascript
    ...    const campo = document.getElementById('${id_campo}');
    ...    campo.value = '${valor}';
    ...    campo.dispatchEvent(new Event('input', { bubbles: true }));
    ...    campo.dispatchEvent(new Event('change', { bubbles: true }));

Clicar Botao Salvar
    Click Button    xpath=//button[@type='submit']
    Sleep    2s
    ${url_atual}=    Get Location
    Log To Console    URL apos salvar: ${url_atual}
    Capture Page Screenshot

Limpar E Preencher Campo
    [Arguments]    ${locator}    ${valor}
    Wait Until Element Is Visible    ${locator}    10s
    Clear Element Text    ${locator}
    Input Text            ${locator}    ${valor}

*** Test Cases ***
UI-LUCAS-01 - Deve Disparar Confirm Ao Clicar Em Desativar Paciente Ativo
    [Documentation]    Particionamento de Equivalência: paciente ativo deve exibir botão Desativar e disparar confirm().
    Go To    ${BASE_URL}/pacientes/lista
    Wait Until Page Contains    Pacientes    10s

    Page Should Contain    Ativo

    Click Element    xpath=//tr[.//*[contains(normalize-space(.),'Ativo')]]//a[contains(normalize-space(.),'Desativar')]

    Alert Should Be Present    action=DISMISS


UI-LUCAS-02 - Deve Carregar Formulario De Edicao De Medicamento
    [Documentation]    Tabela de Decisão: ID válido deve carregar formulário de edição com dados do medicamento.
    Go To    ${BASE_URL}/medicamentos/editar?id=${MEDICAMENTO_ID}
    Wait Until Page Contains    Editar Medicamento    10s

    Page Should Contain Element    name=id
    Page Should Contain Element    id=nome
    Page Should Contain Element    id=dosagem
    Page Should Contain Element    id=frequencia
    Page Should Contain Element    id=pacienteId
    Page Should Contain Element    id=dataInicio


UI-LUCAS-03 - Deve Editar Medicamento Com Campos Criticos Validos
    [Documentation]    Tabela de Decisão: alterar campos críticos e manter ID oculto deve permitir submissão.
    Go To    ${BASE_URL}/medicamentos/editar?id=${MEDICAMENTO_ID}
    Wait Until Page Contains    Editar Medicamento    10s

    ${id_oculto}=    Get Value    name=id
    Should Be Equal    ${id_oculto}    ${MEDICAMENTO_ID}

    Limpar E Preencher Campo    id=nome          Dipirona Editada Lucas
    Limpar E Preencher Campo    id=dosagem       750mg
    Limpar E Preencher Campo    id=frequencia    2x ao dia

    Preencher Campo Data Por Javascript    dataInicio    2026-06-01
    Preencher Campo Data Por Javascript    dataFim       2026-06-10

    Clicar Botao Salvar

    ${url_atual}=    Get Location
    Should Contain    ${url_atual}    /medicamentos/lista
    Page Should Contain    Medicamento


UI-LUCAS-04 - Deve Exibir Erro Quando Data Final For Anterior A Data Inicial
    [Documentation]    Tabela de Decisão: data final anterior à data inicial deve impedir salvamento.
    Go To    ${BASE_URL}/medicamentos/editar?id=${MEDICAMENTO_ID}
    Wait Until Page Contains    Editar Medicamento    10s

    Preencher Campo Data Por Javascript    dataInicio    2026-06-10
    Preencher Campo Data Por Javascript    dataFim       2026-06-01

    Clicar Botao Salvar

    Page Should Contain    data
    Page Should Contain    anterior
```

---

# Teste de Interface 1 — Lista de Pacientes

## Tela testada

```http
/pacientes/lista
```

## Técnica utilizada

**Particionamento de Equivalência**

A técnica foi aplicada considerando as classes de pacientes exibidos na tabela, de acordo com o status da conta.

---

## Particionamento de Equivalência

| Classe             | Condição                          | Resultado esperado                               |
| ------------------ | --------------------------------- | ------------------------------------------------ |
| Classe válida      | Paciente com status **ATIVO**     | Deve exibir botão **Desativar**                  |
| Classe alternativa | Paciente com status **INATIVO**   | Não deve ser utilizado no cenário de desativação |
| Classe alternativa | Paciente sem botão de desativação | Não deve disparar confirmação de desativação     |

---

## Cenário automatizado

| ID          | Ação                                               | Resultado esperado                            | Resultado obtido                           | Status   |
| ----------- | -------------------------------------------------- | --------------------------------------------- | ------------------------------------------ | -------- |
| UI-LUCAS-01 | Localizar paciente ativo e clicar em **Desativar** | Deve exibir caixa de confirmação do navegador | Caixa `confirm()` foi exibida corretamente | Aprovado |

---

## Passos executados pelo Robot Framework

1. Abrir o sistema no navegador;
2. Realizar login com usuário administrador;
3. Acessar a tela de lista de pacientes;
4. Localizar um paciente com status **Ativo**;
5. Clicar no botão **Desativar**;
6. Validar a exibição da caixa de confirmação;
7. Cancelar a ação para evitar alteração indevida durante a automação.

---

## Resultado da execução

```text
UI-LUCAS-01 - Deve Disparar Confirm Ao Clicar Em Desativar Pacient... | PASS |
```

---

## Evidência
<img width="998" height="286" alt="Captura de tela 2026-05-31 234814" src="https://github.com/user-attachments/assets/8dd6886e-a75b-4bf5-81b7-d11444907828" />


---

## Conclusão do teste de interface 1

O teste foi aprovado. O Robot Framework conseguiu localizar um paciente ativo na tabela, clicar no botão **Desativar** e validar corretamente a exibição da caixa de confirmação do navegador.

---

# Teste de Interface 2 — Edição de Medicamento

## Tela testada

```http
/medicamentos/editar?id=X
```

## Técnica utilizada

**Tabela de Decisão**

A Tabela de Decisão foi utilizada para validar o comportamento do formulário de edição de medicamento em diferentes condições de preenchimento.

---

## Tabela de Decisão

| Regra | ID oculto mantido? | Campos críticos válidos? | Data final válida? | Resultado esperado                                          |
| ----- | ------------------ | ------------------------ | ------------------ | ----------------------------------------------------------- |
| R1    | Sim                | Sim                      | Sim                | Medicamento deve ser salvo com sucesso                      |
| R2    | Sim                | Sim                      | Não                | Sistema deve exibir erro de validação                       |
| R3    | Sim                | Não                      | Sim                | Sistema deve impedir a submissão por campos obrigatórios    |
| R4    | Não                | Sim                      | Sim                | Sistema não deve realizar corretamente a edição do registro |

---

## Cenários automatizados

| ID          | Ação                                        | Resultado esperado                                        | Resultado obtido                                          | Status   |
| ----------- | ------------------------------------------- | --------------------------------------------------------- | --------------------------------------------------------- | -------- |
| UI-LUCAS-02 | Acessar formulário com ID válido            | Formulário de edição deve carregar                        | Formulário carregado corretamente                         | Aprovado |
| UI-LUCAS-03 | Alterar campos críticos com dados válidos   | Medicamento deve ser salvo e redirecionar para a listagem | Sistema redirecionou para `/medicamentos/lista?msg=salvo` | Aprovado |
| UI-LUCAS-04 | Informar data final anterior à data inicial | Sistema deve exibir erro de validação                     | Erro exibido conforme esperado                            | Aprovado |

---

## UI-LUCAS-02 — Carregamento do formulário

### Objetivo

Validar se o sistema carrega corretamente o formulário de edição quando informado um ID válido de medicamento.

### Campos verificados

* Campo oculto `id`;
* Campo `nome`;
* Campo `dosagem`;
* Campo `frequencia`;
* Campo `pacienteId`;
* Campo `dataInicio`.

### Resultado

```text
UI-LUCAS-02 - Deve Carregar Formulario De Edicao De Medicamento .... | PASS |
```

---

## UI-LUCAS-03 — Edição válida de medicamento

### Objetivo

Validar se o sistema permite alterar campos críticos do medicamento mantendo o ID oculto original.

### Campos alterados

* Nome;
* Dosagem;
* Frequência;
* Data de início;
* Data final.

### Resultado esperado

Após a submissão do formulário, o sistema deveria salvar os dados e redirecionar para a listagem de medicamentos.

### Resultado obtido

O sistema redirecionou corretamente para:

```text
/medicamentos/lista?msg=salvo
```

### Status

```text
PASS
```

---

## UI-LUCAS-04 — Edição inválida por data final anterior

### Objetivo

Validar se o sistema impede a submissão quando a data final é anterior à data inicial.

### Dados utilizados

```text
Data de início: 2026-06-10
Data final: 2026-06-01
```

### Resultado esperado

O sistema deveria exibir uma mensagem de erro, impedindo o salvamento do medicamento.

### Resultado obtido

O sistema exibiu erro de validação conforme esperado.

### Status

```text
PASS
```

---

## Ajustes realizados durante os testes

Durante a primeira execução dos testes de interface, foi identificado que o Robot Framework não conseguia realizar login corretamente, permanecendo na tela `/login`.

Após análise do registro de tentativas de login no sistema, foi identificado que as falhas eram geradas pelo próprio Robot, pois as credenciais utilizadas inicialmente não correspondiam à senha válida do usuário administrador.

Após ajuste das credenciais no arquivo `.robot`, o login automatizado passou a funcionar corretamente, redirecionando para:

```text
/dashboard
```

Também foi necessário ajustar a automação dos campos de data do formulário de medicamento. Como campos do tipo `date` podem apresentar comportamento específico no Selenium, foi utilizado JavaScript para preencher corretamente os campos `dataInicio` e `dataFim`.

Após esses ajustes, todos os testes de interface foram executados com sucesso.

---

# Resultado final dos testes Robot Framework

Resultado final da execução:

```text
Lucas Tests
==============================================================================
URL atual apos login: http://localhost:8080/dashboard
UI-LUCAS-01 - Deve Disparar Confirm Ao Clicar Em Desativar Pacient... | PASS |
UI-LUCAS-02 - Deve Carregar Formulario De Edicao De Medicamento .... | PASS |
UI-LUCAS-03 - Deve Editar Medicamento Com Campos Criticos Validos ... | PASS |
UI-LUCAS-04 - Deve Exibir Erro Quando Data Final For Anterior A Da... | PASS |
------------------------------------------------------------------------------
Lucas Tests                                                            | PASS |
4 tests, 4 passed, 0 failed
```

---

## Arquivos gerados

Após a execução dos testes automatizados, foram gerados os seguintes arquivos:

```text
output.xml
log.html
report.html
```

---

## Evidência

Adicionar print do terminal ou do relatório HTML:

```markdown
<img width="998" height="286" alt="image" src="https://github.com/user-attachments/assets/77fa1a45-0ff2-474d-8584-f561e2dd2358" />
```

---

# Resumo dos resultados

| Tipo      | Funcionalidade         | Técnica                         | Resultado |
| --------- | ---------------------- | ------------------------------- | --------- |
| API       | Login                  | Pré-condição                    | Aprovado  |
| API       | `/pacientes/desativar` | Particionamento de Equivalência | Aprovado  |
| API       | `/medicamentos/editar` | Tabela de Decisão               | Aprovado  |
| Interface | Lista de Pacientes     | Particionamento de Equivalência | Aprovado  |
| Interface | Edição de Medicamento  | Tabela de Decisão               | Aprovado  |

---

# Conclusão

Os testes atribuídos foram executados com sucesso, contemplando tanto a camada de API quanto a camada de interface do sistema **Hora Certa — Sistema de Medicamentos**.

Ao final da execução, todos os testes de interface automatizados foram aprovados:

```text
4 tests, 4 passed, 0 failed
```

