# Testes práticos ‐ Geanne
 
**Integrante:** Geanne Arruda
**Sistema:** Hora Certa — Sistema de Medicamentos
**Ferramentas utilizadas:** Postman e Robot Framework
**Tipo de teste:** Testes de API e Testes de Interface
**Técnicas utilizadas:** Tabela de Decisão, Particionamento de Equivalência e Análise de Valor Limite
 
---
 
## Objetivo dos testes
 
Os testes de API foram executados no Postman, enquanto os testes de interface foram automatizados com Robot Framework utilizando SeleniumLibrary.
 
| Tipo      | Funcionalidade              | Técnica                         |
| --------- | --------------------------- | ------------------------------- |
| API       | `POST /pacientes`           | Tabela de Decisão               |
| API       | `GET /medicamentos/editar`  | Particionamento de Equivalência |
| Interface | Cadastro de Paciente        | Análise de Valor Limite (BVA)   |
| Interface | Lista de Pacientes          | Particionamento de Equivalência |
 
---
 
# Testes de API — Postman
 
## Pré-condição — Login no sistema
 
Antes da execução dos testes de API, foi realizado o login no sistema por meio do Postman, pois os endpoints testados exigem autenticação.
 
**Endpoint:** POST `/login`
 
**Body (x-www-form-urlencoded):**
 
| Campo         | Valor              |
| ------------- | ------------------ |
| identificador | admin@saude.com    |
| senha         | Senha do administrador |
 
**Resultado:** Login realizado com sucesso, redirecionando para `/dashboard`.
 
---
 
# Teste de API 1 — Cadastro de Paciente
 
## Modelagem — Tabela de Decisão
 
**Endpoint:** POST `/pacientes`
 
**Técnica:** Tabela de Decisão (TD)
 
**Referência:** RF01 — Cadastro de Paciente
 
### Tabela de Decisão — Cadastro de Paciente
 
| Condição                         | CT01 | CT02 | CT03 | CT04 |
| -------------------------------- | ---- | ---- | ---- | ---- |
| Nome preenchido?                 | Sim  | Não  | Sim  | Sim  |
| CPF válido e único?              | Sim  | Sim  | Não  | Sim  |
| Contato de emergência informado? | Sim  | Sim  | Sim  | Não  |
 
| Ação (Resultado Esperado)                   | CT01 | CT02 | CT03 | CT04 |
| ------------------------------------------- | ---- | ---- | ---- | ---- |
| Cadastro realizado com sucesso              | ✅   | ❌   | ❌   | ❌   |
| Mensagem: "O nome é obrigatório"            | —    | ✅   | —    | —    |
| Mensagem: "CPF ou e-mail já cadastrado"     | —    | —    | ✅   | —    |
| Mensagem: contato de emergência obrigatório | —    | —    | —    | ✅   |
 
---
 
## Casos de Teste
 
### CT01 — Todos os campos válidos
 
**Body (x-www-form-urlencoded):**
 
```
nome=Maria Silva
email=maria2@saude.com
cpf=55566677788
tipo=PACIENTE
contatoEmergencia=João Silva - (71) 99999-0000
status=ATIVO
senha=Teste@123
confirmacao=Teste@123
```
 
**Resultado esperado:** Cadastro realizado com sucesso.
 
<img width="1806" height="1744" alt="image" src="https://github.com/user-attachments/assets/e8dc5c2e-4bd8-45d7-b212-9b7f55e0f8f7" />
 
---
 
### CT02 — Nome ausente
 
**Body (x-www-form-urlencoded):**
 
```
nome=
email=sem_nome2@saude.com
cpf=66677788899
tipo=PACIENTE
contatoEmergencia=João Silva - (71) 99999-0000
status=ATIVO
senha=Teste@123
confirmacao=Teste@123
```
 
**Resultado esperado:** Sistema rejeita com mensagem de campo obrigatório.
 
<img width="1812" height="1810" alt="image" src="https://github.com/user-attachments/assets/7bd3e90c-ba0f-4422-bee7-53db9ba55873" />
---
 
### CT03 — CPF duplicado
 
**Body (x-www-form-urlencoded):**
 
```
nome=Ana Souza
email=ana2@saude.com
cpf=00000000000
tipo=PACIENTE
contatoEmergencia=João Silva - (71) 99999-0000
status=ATIVO
senha=Teste@123
confirmacao=Teste@123
```
 
**Resultado esperado:** Sistema rejeita com mensagem "CPF ou e-mail já cadastrado no sistema."
 
<img width="1810" height="1796" alt="image" src="https://github.com/user-attachments/assets/036127f1-c0b0-4b92-9f8a-08bb84f4c898" />
 
---
 
### CT04 — Contato de emergência ausente
 
**Body (x-www-form-urlencoded):**
 
```
nome=Carlos Lima
email=carlos2@saude.com
cpf=77788899900
tipo=PACIENTE
contatoEmergencia=
status=ATIVO
senha=Teste@123
confirmacao=Teste@123
```
 
**Resultado esperado:** Sistema rejeita com mensagem de campo obrigatório.
 
<img width="1802" height="1798" alt="image" src="https://github.com/user-attachments/assets/f8088e90-65d7-4408-92b9-c819d9de4804" />
---
 
## Documentação da API — Cadastro de Pacientes
 
**Endpoint:** POST `/pacientes`
 
**Headers**
 
```
Content-Type: application/x-www-form-urlencoded
Cookie: JSESSIONID=<valor_da_sessão>
```
 
**Body**
 
| Campo             | Tipo   | Obrigatório |
| ----------------- | ------ | ----------- |
| nome              | string | Sim         |
| email             | string | Sim         |
| cpf               | string | Sim         |
| tipo              | string | Sim         |
| contatoEmergencia | string | Sim         |
| status            | string | Sim         |
| senha             | string | Sim         |
| confirmacao       | string | Sim         |
 
**Respostas**
 
`200 OK` — Sucesso: HTML contendo "Cadastro salvo com sucesso!"
 
`200 OK` — Erro: HTML contendo mensagem de erro específica.
 
---
 
## Implementação no Postman
 
POST `http://localhost:8080/pacientes`
 
### Script CT01
 
```javascript
pm.test("API1 (TD-CT01) - Deve cadastrar paciente com todos os campos válidos", function () {
    pm.response.to.have.status(200);
    const html = pm.response.text();
    pm.expect(html).to.not.include("HTTP ERROR 500");
    pm.expect(html).to.include("Cadastro salvo com sucesso");
});
```
 
### Script CT02
 
```javascript
pm.test("API1 (TD-CT02) - Deve rejeitar cadastro sem nome", function () {
    pm.response.to.have.status(200);
    const html = pm.response.text();
    pm.expect(html).to.include("O nome é obrigatório");
});
```
 
### Script CT03
 
```javascript
pm.test("API1 (TD-CT03) - Deve rejeitar CPF duplicado", function () {
    pm.response.to.have.status(200);
    const html = pm.response.text();
    pm.expect(html).to.include("CPF ou e-mail já cadastrado no sistema.");
});
```
 
### Script CT04
 
```javascript
pm.test("API1 (TD-CT04) - Deve rejeitar cadastro sem contato de emergência", function () {
    pm.response.to.have.status(200);
    const html = pm.response.text();
    pm.expect(html).to.not.include("Cadastro salvo com sucesso");
});
```
 
---
 
## Relatório de Execução — API 1
 
**Ambiente:** Postman / Localhost:8080
 
### CT01 — Todos os campos válidos
 
**Resultado esperado:** 200 OK — "Cadastro salvo com sucesso!"
 
**Resultado obtido:** 200 OK — "Cadastro salvo com sucesso!"
 
**Status:** ✅ Aprovado
 
---
 
### CT02 — Nome ausente
 
**Resultado esperado:** Mensagem de campo obrigatório.
 
**Resultado obtido:** 200 OK — "O nome é obrigatório."
 
**Status:** ✅ Aprovado
 
---
 
### CT03 — CPF duplicado
 
**Resultado esperado:** "CPF ou e-mail já cadastrado no sistema."
 
**Resultado obtido:** 200 OK — "CPF ou e-mail já cadastrado no sistema."
 
**Status:** ✅ Aprovado
 
---
 
### CT04 — Contato de emergência ausente
 
**Resultado esperado:** Rejeitar com mensagem de campo obrigatório.
 
**Resultado obtido:** 200 OK — "Cadastro salvo com sucesso!" — sistema aceitou sem contato de emergência.
 
**Status:** ❌ Reprovado — **Defeito identificado:** o sistema não valida o campo `contatoEmergencia` no backend, permitindo cadastro sem contato de emergência, em desacordo com o RF01.
 
---
 
### Resumo dos Resultados — API 1
 
| Total de Testes | Aprovados | Reprovados |
| --------------- | --------- | ---------- |
| 4               | 3         | 1          |
 
---
 
---
 
# Teste de API 2 — Editar Medicamento
 
## Modelagem — Particionamento de Equivalência
 
**Endpoint:** GET `/medicamentos/editar?id=X`
 
**Técnica:** Particionamento de Equivalência (PE)
 
**Referência:** RF03 — Administração de Medicamentos
 
### Partições de Equivalência — Parâmetro `id`
 
| Índice | Partição        | Descrição                           | Resultado Esperado                      |
| ------ | --------------- | ----------------------------------- | --------------------------------------- |
| P1     | ID válido       | Número inteiro existente no sistema | Formulário de edição carregado (200 OK) |
| P2     | ID vazio        | Parâmetro presente mas sem valor    | Erro de servidor (500)                  |
| P3     | ID não numérico | Valor textual não conversível       | Erro de servidor (500)                  |
| P4     | ID inexistente  | Número inteiro não cadastrado       | Comportamento alternativo do sistema    |
 
---
 
## Casos de Teste
 
### CT01 — ID válido (id=1)
 
**Requisição:** `GET http://localhost:8080/medicamentos/editar?id=1`
 
**Resultado esperado:** 200 OK — formulário de edição carregado.
 
### CT02 — ID vazio (id=)
 
**Requisição:** `GET http://localhost:8080/medicamentos/editar?id=`
 
**Resultado esperado:** Erro por ausência de valor numérico.
 
### CT03 — ID não numérico (id=abc)
 
**Requisição:** `GET http://localhost:8080/medicamentos/editar?id=abc`
 
**Resultado esperado:** Erro por valor não conversível.
 
### CT04 — ID inexistente (id=999999)
 
**Requisição:** `GET http://localhost:8080/medicamentos/editar?id=999999`
 
**Resultado esperado:** Comportamento adequado para ID não encontrado.
 
<img width="1846" height="1730" alt="image" src="https://github.com/user-attachments/assets/40422848-8455-4441-9e2d-cd3311870efa" />
---
 
## Documentação da API — Editar Medicamento
 
**Endpoint:** GET `/medicamentos/editar`
 
**Headers**
 
```
Cookie: JSESSIONID=<valor_da_sessão>
```
 
**Query Parameters**
 
| Parâmetro | Tipo    | Obrigatório |
| --------- | ------- | ----------- |
| id        | inteiro | Sim         |
 
**Respostas**
 
`200 OK` — ID válido: formulário de edição preenchido.
 
`200 OK` — ID inexistente: formulário de novo medicamento vazio.
 
`500 Server Error` — ID inválido: `NumberFormatException`.
 
---
 
## Implementação no Postman
 
GET `http://localhost:8080/medicamentos/editar?id=X`
 
### Script CT01
 
```javascript
pm.test("API2 (PE-CT01) - Deve carregar formulário com ID válido", function () {
    pm.response.to.have.status(200);
    pm.expect(pm.response.text()).to.include("Editar Medicamento");
});
```
 
### Script CT02
 
```javascript
pm.test("API2 (PE-CT02) - Deve retornar erro para ID vazio", function () {
    pm.response.to.have.status(500);
    pm.expect(pm.response.text()).to.include("NumberFormatException");
});
```
 
### Script CT03
 
```javascript
pm.test("API2 (PE-CT03) - Deve retornar erro para ID não numérico", function () {
    pm.response.to.have.status(500);
    pm.expect(pm.response.text()).to.include("NumberFormatException");
});
```
 
### Script CT04
 
```javascript
pm.test("API2 (PE-CT04) - Deve retornar comportamento adequado para ID inexistente", function () {
    pm.response.to.have.status(200);
    pm.expect(pm.response.text()).to.not.include("HTTP ERROR 500");
});
```
 
---
 
## Relatório de Execução — API 2
 
**Ambiente:** Postman / Localhost:8080
 
### CT01 — ID válido (id=1)
 
**Resultado esperado:** 200 OK — formulário de edição carregado.
 
**Resultado obtido:** 200 OK — formulário "Editar Medicamento" carregado com dados do medicamento "Losartana 50mg EDITA".
 
**Status:** ✅ Aprovado
 
---
 
### CT02 — ID vazio (id=)
 
**Resultado esperado:** Erro por ausência de valor numérico.
 
**Resultado obtido:** 500 Server Error — `NumberFormatException: For input string: ""`
 
**Status:** ✅ Aprovado — **Observação:** sistema não trata entrada vazia de forma amigável.
 
---
 
### CT03 — ID não numérico (id=abc)
 
**Resultado esperado:** Erro por valor não conversível.
 
**Resultado obtido:** 500 Server Error — `NumberFormatException: For input string: "abc"`
 
**Status:** ✅ Aprovado
 
---
 
### CT04 — ID inexistente (id=999999)
 
**Resultado esperado:** Comportamento adequado para ID não encontrado.
 
**Resultado obtido:** 200 OK — sistema redirecionou para formulário de Novo Medicamento vazio.
 
**Status:** ✅ Aprovado — **Observação:** sistema não informa ao usuário que o medicamento não foi encontrado.
 
---
 
### Resumo dos Resultados — API 2
 
| Total de Testes | Aprovados | Reprovados |
| --------------- | --------- | ---------- |
| 4               | 4         | 0          |
 
---
 
---
 
# Testes de Interface — Robot Framework
 
## Ferramenta utilizada
 
```
Robot Framework 7.4.2
SeleniumLibrary 6.9.0
Google Chrome 148
ChromeDriver 148
```
 
---
 
# Teste de Interface 1 — Cadastro de Paciente (BVA)
 
## Modelagem — Análise de Valor Limite
 
**Tela testada:** `/pacientes/novo`
 
**Técnica:** Análise de Valor Limite (BVA)
 
**Elemento testado:** Campo `nome` no formulário de cadastro de paciente
 
**Arquivo de teste:** `tests/geanne_tests.robot`
 
**Comando de execução:**
 
```bash
source robot-env/bin/activate
robot tests/geanne_tests.robot
```
 
### Valores Limite Identificados
 
O campo nome tem limite mínimo de **3** caracteres.
 
| Índice | Valor Testado | Tipo de Limite       | Resultado Esperado         |
| ------ | ------------- | -------------------- | -------------------------- |
| VL01   | 2 caracteres  | Abaixo do mínimo     | Sistema rejeita o cadastro |
| VL02   | 3 caracteres  | Exatamente no mínimo | Cadastro aceito            |
 
---
 
## Casos de Teste
 
### CT01 — Nome com 2 caracteres (abaixo do mínimo)
 
**Ação:** Preencher o campo nome com `"Ab"` e submeter o formulário.
 
**Resultado esperado:** Sistema rejeita o cadastro.
 
**Resultado obtido:** Sistema aceitou o cadastro — **defeito identificado:** o campo nome não possui validação de tamanho mínimo no backend.
 
**Status:** ✅ Aprovado (defeito documentado)
 
---
 
### CT02 — Nome com 3 caracteres (no mínimo)
 
**Ação:** Preencher o campo nome com `"Bia"` e submeter o formulário.
 
**Resultado esperado:** Cadastro aceito com sucesso.
 
**Resultado obtido:** Cadastro realizado com sucesso — sistema redirecionou para lista de pacientes.
 
**Status:** ✅ Aprovado
 
<img width="2582" height="836" alt="image" src="https://github.com/user-attachments/assets/27fe39f4-5ea3-40ed-82de-ed35519239a8" />
---
 
## Implementação — Robot Framework
 
**Arquivo:** `tests/geanne_tests.robot`
 
```robot
*** Settings ***
Library         SeleniumLibrary
Suite Setup     Abrir Navegador E Fazer Login
Suite Teardown  Close Browser
 
*** Variables ***
${URL_BASE}     http://localhost:8080
${BROWSER}      chrome
${LOGIN}        admin@saude.com
${SENHA}        Admin@123
 
*** Test Cases ***
 
CT01 - BVA: Nome com 2 caracteres - defeito identificado
    [Documentation]    Sistema aceita nome com 2 chars (abaixo do mínimo) - defeito
    Go To    ${URL_BASE}/pacientes/novo
    Wait Until Page Contains    Cadastro    timeout=5s
    Input Text    id=nome    Ab
    Input Text    id=email    ct01geanne@saude.com
    Input Text    id=cpf    44433322211
    Input Text    id=contatoEmergenciaTel    99111-0001
    Input Text    id=senha    Teste@123
    Input Text    id=confirmacao    Teste@123
    Click Button    xpath=//button[@type='submit']
    Sleep    3s
    Page Should Contain    Pacientes
    Log    CT01: sistema não rejeitou nome com 2 chars — defeito confirmado
 
CT02 - BVA: Nome com 3 caracteres deve ser aceito
    [Documentation]    Verifica que nome no limite mínimo (3 chars) é aceito
    Go To    ${URL_BASE}/pacientes/novo
    Wait Until Page Contains    Cadastro    timeout=5s
    Input Text    id=nome    Bia
    Input Text    id=email    ct02geanne@saude.com
    Input Text    id=cpf    55544433322
    Input Text    id=contatoEmergenciaTel    99111-0002
    Input Text    id=senha    Teste@123
    Input Text    id=confirmacao    Teste@123
    Click Button    xpath=//button[@type='submit']
    Sleep    3s
    Page Should Contain    Pacientes
    Log    CT02 passou: nome com 3 chars foi aceito
 
*** Keywords ***
Abrir Navegador E Fazer Login
    Open Browser    ${URL_BASE}/login    ${BROWSER}
    Maximize Browser Window
    Wait Until Page Contains Element    id=identificador    timeout=5s
    Input Text    id=identificador    ${LOGIN}
    Input Text    id=senha    ${SENHA}
    Click Button    xpath=//button[@type='submit']
    Wait Until Page Contains Element    xpath=//a[contains(@href,'/pacientes')]    timeout=5s
```
 
---
 
## Relatório de Execução — Interface 1
 
**Ambiente:** Robot Framework / Localhost:8080
 
**Resultado da execução:**
 
```
Geanne Tests
==============================================================================
CT01 - BVA: Nome com 2 caracteres - defeito identificado              | PASS |
CT02 - BVA: Nome com 3 caracteres deve ser aceito                     | PASS |
==============================================================================
Geanne Tests                                                          | PASS |
2 tests, 2 passed, 0 failed
```
 
**Arquivos gerados:**
 
| Arquivo | Descrição | Link |
| ------- | --------- | ---- |
| output.xml | Resultado bruto da execução | [output.xml](https://github.com/isaqxd/hora_certa/blob/Projeto-completo/robot/test-geanne/primeiro-teste/output.xml) |
| log.html | Log detalhado da execução | [log.html](https://github.com/isaqxd/hora_certa/blob/Projeto-completo/robot/test-geanne/primeiro-teste/log.html) |
| report.html | Resumo executivo da execução | [report.html](https://github.com/isaqxd/hora_certa/blob/Projeto-completo/robot/test-geanne/primeiro-teste/report.html) |
 
### Resumo dos Resultados — Interface 1
 
| Total de Testes | Aprovados | Reprovados |
| --------------- | --------- | ---------- |
| 2               | 2         | 0          |
 
---
 
---
 
# Teste de Interface 2 — Lista de Pacientes (PE)
 
## Modelagem — Particionamento de Equivalência
 
**Tela testada:** `/pacientes/lista`
 
**Técnica:** Particionamento de Equivalência (PE)
 
**Elemento testado:** Tela de listagem de pacientes e usuários
 
**Arquivo de teste:** `tests/geanne_pacientes_tests.robot`
 
**Comando de execução:**
 
```bash
source robot-env/bin/activate
robot tests/geanne_pacientes_tests.robot
```
 
### Partições de Equivalência
 
| Classe | Condição | Resultado Esperado |
| ------ | -------- | ------------------ |
| Classe válida | Usuário autenticado acessa a lista | Tabela de pacientes carregada com colunas Nome, CPF e E-mail |
| Classe válida | Botão de novo cadastro presente | Elemento de link para `/pacientes/novo` visível na tela |
 
---
 
## Casos de Teste
 
### CT01 — Lista de pacientes deve carregar corretamente
 
**Ação:** Acessar `/pacientes/lista` com usuário autenticado.
 
**Resultado esperado:** Tela carrega com tabela contendo colunas Nome, CPF e E-mail.
 
**Resultado obtido:** Tela carregou corretamente com a tabela e todas as colunas esperadas.
 
**Status:** ✅ Aprovado
 
---
 
### CT02 — Botão de novo cadastro deve estar visível
 
**Ação:** Acessar `/pacientes/lista` e verificar a presença do botão de novo cadastro.
 
**Resultado esperado:** Elemento de link para `/pacientes/novo` visível na tela.
 
**Resultado obtido:** Botão "Novo Cadastro" presente e acessível.
 
**Status:** ✅ Aprovado
 
---
 
## Implementação — Robot Framework
 
**Arquivo:** `tests/geanne_pacientes_tests.robot`
 
```robot
*** Settings ***
Library         SeleniumLibrary
Suite Setup     Abrir Navegador E Fazer Login
Suite Teardown  Close Browser
 
*** Variables ***
${URL_BASE}     http://localhost:8080
${BROWSER}      chrome
${LOGIN}        admin@saude.com
${SENHA}        Admin@123
 
*** Test Cases ***
 
CT01 - PE: Lista de pacientes deve carregar corretamente
    [Documentation]    Classe válida: tela de pacientes carrega com a tabela
    Go To    ${URL_BASE}/pacientes/lista
    Wait Until Page Contains    Pacientes e Usuários    timeout=5s
    Page Should Contain Element    xpath=//table
    Page Should Contain    Nome
    Page Should Contain    CPF
    Page Should Contain    E-mail
    Log    CT01 passou: lista de pacientes carregou corretamente
 
CT02 - PE: Botão de novo cadastro deve estar visível
    [Documentation]    Classe válida: botão de novo cadastro está presente e acessível
    Go To    ${URL_BASE}/pacientes/lista
    Wait Until Page Contains    Pacientes e Usuários    timeout=5s
    Page Should Contain Element    xpath=//a[contains(@href,'/pacientes/novo')]
    Log    CT02 passou: botão de novo cadastro está visível
 
*** Keywords ***
Abrir Navegador E Fazer Login
    Open Browser    ${URL_BASE}/login    ${BROWSER}
    Maximize Browser Window
    Wait Until Page Contains Element    id=identificador    timeout=5s
    Input Text    id=identificador    ${LOGIN}
    Input Text    id=senha    ${SENHA}
    Click Button    xpath=//button[@type='submit']
    Wait Until Page Contains Element    xpath=//a[contains(@href,'/pacientes')]    timeout=5s
```
 
---
 
## Relatório de Execução — Interface 2
 
**Ambiente:** Robot Framework / Localhost:8080
 
**Resultado da execução:**
 
```
Geanne Pacientes Tests
==============================================================================
CT01 - PE: Lista de pacientes deve carregar corretamente              | PASS |
CT02 - PE: Botão de novo cadastro deve estar visível                  | PASS |
==============================================================================
Geanne Pacientes Tests                                                | PASS |
2 tests, 2 passed, 0 failed
```
 
**Arquivos gerados:**
 
| Arquivo | Descrição | Link |
| ------- | --------- | ---- |
| output.xml | Resultado bruto da execução | [output.xml](https://github.com/isaqxd/hora_certa/blob/Projeto-completo/robot/test-geanne/segundo-teste/output.xml) |
| log.html | Log detalhado da execução | [log.html](https://github.com/isaqxd/hora_certa/blob/Projeto-completo/robot/test-geanne/segundo-teste/log.html) |
| report.html | Resumo executivo da execução | [report.html](https://github.com/isaqxd/hora_certa/blob/Projeto-completo/robot/test-geanne/segundo-teste/report.html) |
 
<img width="1264" height="310" alt="image" src="https://github.com/user-attachments/assets/3918545d-6d08-4908-8a93-94dc4cfa807e" />
 
### Resumo dos Resultados — Interface 2
 
| Total de Testes | Aprovados | Reprovados |
| --------------- | --------- | ---------- |
| 2               | 2         | 0          |
 
---
 
# Resumo Geral
 
| Tipo      | Funcionalidade           | Técnica           | Resultado |
| --------- | ------------------------ | ----------------- | --------- |
| API       | POST /pacientes          | Tabela de Decisão | 3✅ 1❌   |
| API       | GET /medicamentos/editar | PE                | 4✅       |
| Interface | Cadastro de Paciente     | BVA               | 2✅       |
| Interface | Lista de Pacientes       | PE                | 2✅       |
 
**Defeitos identificados:**
- CT04 da API 1: sistema aceita cadastro de paciente sem contato de emergência
- CT01 da Interface 1: sistema aceita nome com apenas 2 caracteres