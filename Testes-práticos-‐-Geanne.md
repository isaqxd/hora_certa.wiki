# Testes práticos ‐ Geanne
 
---
 
# Tabela de Decisão: POST /pacientes
 
## Modelagem de Teste de API — Tabela de Decisão
 
**Endpoint:** POST `/pacientes`
 
**Payload Format:** `application/x-www-form-urlencoded`
 
**Técnica:** Tabela de Decisão (TD)
 
**Referência:** RF01 — Cadastro de Paciente
 
### Tabela de Decisão — Cadastro de Paciente
 
| Condição                         | CT01 | CT02 | CT03 | CT04 |
| -------------------------------- | ---- | ---- | ---- | ---- |
| Nome preenchido?                 | Sim  | Não  | Sim  | Sim  |
| CPF válido e único?              | Sim  | Sim  | Não  | Sim  |
| Contato de emergência informado? | Sim  | Sim  | Sim  | Não  |
 
| Ação (Resultado Esperado)                       | CT01 | CT02 | CT03 | CT04 |
| ----------------------------------------------- | ---- | ---- | ---- | ---- |
| Cadastro realizado com sucesso                  | ✅   | ❌   | ❌   | ❌   |
| Mensagem: "O nome é obrigatório"                | —    | ✅   | —    | —    |
| Mensagem: "CPF ou e-mail já cadastrado"         | —    | —    | ✅   | —    |
| Mensagem: contato de emergência obrigatório     | —    | —    | —    | ✅   |
 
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
 
**Resultado esperado:** Sistema rejeita o cadastro com mensagem de campo obrigatório.
 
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
 
*(CPF já existente no banco de dados)*
 
**Resultado esperado:** Sistema rejeita o cadastro com mensagem "CPF ou e-mail já cadastrado no sistema."
 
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
 
**Resultado esperado:** Sistema rejeita o cadastro com mensagem de campo obrigatório.
 
---
 
## Documentação da API — Cadastro de Pacientes
 
**Endpoint:** POST `/pacientes`
 
**Descrição:** Valida as regras de negócio do cadastro de pacientes (RF01), verificando combinações de campos obrigatórios e o comportamento do sistema para cada situação.
 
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
 
`200 OK` — Erro de validação: HTML contendo mensagem de erro específica.
 
---
 
## Implementação no Postman
 
POST `http://localhost:8080/pacientes`
 
### Script de teste — CT01 (Todos os campos válidos)
 
```javascript
pm.test("API (TD-CT01) - Deve cadastrar paciente com todos os campos válidos", function () {
    pm.response.to.have.status(200);
    const html = pm.response.text();
    pm.expect(html).to.not.include("HTTP ERROR 500");
    pm.expect(html).to.include("Cadastro salvo com sucesso");
});
```
 
### Script de teste — CT02 (Nome ausente)
 
```javascript
pm.test("API (TD-CT02) - Deve rejeitar cadastro sem nome", function () {
    pm.response.to.have.status(200);
    const html = pm.response.text();
    pm.expect(html).to.not.include("HTTP ERROR 500");
    pm.expect(html).to.include("O nome é obrigatório");
});
```
 
### Script de teste — CT03 (CPF duplicado)
 
```javascript
pm.test("API (TD-CT03) - Deve rejeitar CPF duplicado com mensagem de erro", function () {
    pm.response.to.have.status(200);
    const html = pm.response.text();
    pm.expect(html).to.not.include("HTTP ERROR 500");
    pm.expect(html).to.include("CPF ou e-mail já cadastrado no sistema.");
});
```
 
### Script de teste — CT04 (Contato de emergência ausente)
 
```javascript
pm.test("API (TD-CT04) - Deve rejeitar cadastro sem contato de emergência", function () {
    pm.response.to.have.status(200);
    const html = pm.response.text();
    pm.expect(html).to.not.include("HTTP ERROR 500");
    pm.expect(html).to.not.include("Cadastro salvo com sucesso");
});
```
 
---
 
## Relatório de Execução de Testes — API Cadastro de Pacientes
 
**Endpoint testado:** POST `/pacientes`
 
**Ambiente:** Postman / Localhost:8080
 
### CT01 — Todos os campos válidos
 
**Resultado esperado:** 200 OK — "Cadastro salvo com sucesso!"
 
**Resultado obtido:** 200 OK — "Cadastro salvo com sucesso!" — paciente apareceu na lista.
 
**Status:** ✅ Aprovado
 
---
 
### CT02 — Nome ausente
 
**Resultado esperado:** Rejeitar com mensagem de campo obrigatório.
 
**Resultado obtido:** 200 OK — "O nome é obrigatório."
 
**Status:** ✅ Aprovado
 
---
 
### CT03 — CPF duplicado
 
**Resultado esperado:** 200 OK — "CPF ou e-mail já cadastrado no sistema."
 
**Resultado obtido:** 200 OK — "CPF ou e-mail já cadastrado no sistema."
 
**Status:** ✅ Aprovado
 
---
 
### CT04 — Contato de emergência ausente
 
**Resultado esperado:** Rejeitar com mensagem de campo obrigatório.
 
**Resultado obtido:** 200 OK — "Cadastro salvo com sucesso!" — sistema aceitou o cadastro sem contato de emergência.
 
**Status:** ❌ Reprovado — **Defeito identificado:** o sistema não valida a obrigatoriedade do campo `contatoEmergencia` no backend, permitindo o cadastro de pacientes sem contato de emergência, em desacordo com o RF01.
 
---
 
### Resumo dos Resultados
 
| Total de Testes | Aprovados | Reprovados |
| --------------- | --------- | ---------- |
| 4               | 3         | 1          |
 
---
# Teste de API 2 — GET /medicamentos/editar
 
## Modelagem de Teste de API — Particionamento de Equivalência
 
**Endpoint:** GET `/medicamentos/editar?id=X`
 
**Técnica:** Particionamento de Equivalência (PE)
 
**Referência:** RF03 — Administração de Medicamentos
 
### Partições de Equivalência — Parâmetro `id`
 
| Índice | Partição         | Descrição                              | Resultado Esperado                        |
| ------ | ---------------- | -------------------------------------- | ----------------------------------------- |
| P1     | ID válido        | Número inteiro existente no sistema    | Formulário de edição carregado (200 OK)   |
| P2     | ID vazio         | Parâmetro presente mas sem valor       | Erro de servidor (500)                    |
| P3     | ID não numérico  | Valor textual não conversível          | Erro de servidor (500)                    |
| P4     | ID inexistente   | Número inteiro não cadastrado          | Comportamento alternativo do sistema      |
 
---
 
## Casos de Teste
 
### CT01 — Partição P1: ID válido
 
**Requisição:**
 
```
GET http://localhost:8080/medicamentos/editar?id=1
```
 
**Resultado esperado:** 200 OK — formulário de edição do medicamento carregado.
 
---
 
### CT02 — Partição P2: ID vazio
 
**Requisição:**
 
```
GET http://localhost:8080/medicamentos/editar?id=
```
 
**Resultado esperado:** Sistema retorna erro por ausência de valor numérico.
 
---
 
### CT03 — Partição P3: ID não numérico
 
**Requisição:**
 
```
GET http://localhost:8080/medicamentos/editar?id=abc
```
 
**Resultado esperado:** Sistema retorna erro por valor não conversível para número.
 
---
 
### CT04 — Partição P4: ID inexistente
 
**Requisição:**
 
```
GET http://localhost:8080/medicamentos/editar?id=999999
```
 
**Resultado esperado:** Sistema retorna comportamento adequado para ID não encontrado.
 
---
 
## Documentação da API — Editar Medicamento
 
**Endpoint:** GET `/medicamentos/editar`
 
**Descrição:** Carrega o formulário de edição de um medicamento existente no sistema, a partir de seu identificador único.
 
**Pré-condição:** Usuário autenticado com sessão válida (JSESSIONID ativo).
 
### Requisição
 
**Headers**
 
```
Cookie: JSESSIONID=<valor_da_sessão>
```
 
**Query Parameters**
 
| Parâmetro | Tipo    | Obrigatório | Descrição                        |
| --------- | ------- | ----------- | -------------------------------- |
| id        | inteiro | Sim         | Identificador único do medicamento |
 
### Respostas
 
**200 OK — ID válido e existente**
 
Body HTML contendo o formulário de edição preenchido com os dados do medicamento.
 
**200 OK — ID inexistente**
 
Body HTML contendo o formulário de novo medicamento vazio.
 
**500 Server Error — ID inválido**
 
```
HTTP ERROR 500 java.lang.NumberFormatException: For input string: ""
```
 
---
 
## Implementação no Postman
 
GET `http://localhost:8080/medicamentos/editar?id=X`
 
**Headers**
 
```
Cookie: JSESSIONID=<valor_da_sessão>
```
 
### Script de teste — CT01 (ID válido)
 
```javascript
pm.test("API2 (PE-CT01) - Deve carregar formulário de edição com ID válido", function () {
    pm.response.to.have.status(200);
    const html = pm.response.text();
    pm.expect(html).to.include("Editar Medicamento");
    pm.expect(html).to.not.include("HTTP ERROR 500");
});
```
 
### Script de teste — CT02 (ID vazio)
 
```javascript
pm.test("API2 (PE-CT02) - Deve retornar erro para ID vazio", function () {
    pm.response.to.have.status(500);
    const html = pm.response.text();
    pm.expect(html).to.include("NumberFormatException");
});
```
 
### Script de teste — CT03 (ID não numérico)
 
```javascript
pm.test("API2 (PE-CT03) - Deve retornar erro para ID não numérico", function () {
    pm.response.to.have.status(500);
    const html = pm.response.text();
    pm.expect(html).to.include("NumberFormatException");
    pm.expect(html).to.include("abc");
});
```
 
### Script de teste — CT04 (ID inexistente)
 
```javascript
pm.test("API2 (PE-CT04) - Deve retornar comportamento adequado para ID inexistente", function () {
    pm.response.to.have.status(200);
    const html = pm.response.text();
    pm.expect(html).to.not.include("HTTP ERROR 500");
});
```
 
---
 
## Relatório de Execução de Testes — GET /medicamentos/editar
 
**Endpoint testado:** GET `/medicamentos/editar?id=X`
 
**Ambiente:** Postman / Localhost:8080
 
**Data de execução:** 01/06/2026
 
### CT01 — ID válido (id=1)
 
**Resultado esperado:** 200 OK — formulário de edição carregado.
 
**Resultado obtido:** 200 OK — formulário "Editar Medicamento" carregado com dados do medicamento "Losartana 50mg EDITA".
 
**Status:** ✅ Aprovado
 
---
 
### CT02 — ID vazio (id=)
 
**Resultado esperado:** Erro por ausência de valor numérico.
 
**Resultado obtido:** 500 Server Error — `java.lang.NumberFormatException: For input string: ""`
 
**Status:** ✅ Aprovado — **Observação:** o sistema não trata a entrada vazia de forma amigável, retornando um erro 500 em vez de uma mensagem de validação adequada.
 
---
 
### CT03 — ID não numérico (id=abc)
 
**Resultado esperado:** Erro por valor não conversível.
 
**Resultado obtido:** 500 Server Error — `java.lang.NumberFormatException: For input string: "abc"`
 
**Status:** ✅ Aprovado — **Observação:** mesma falta de tratamento do CT02, o sistema expõe o erro interno ao invés de retornar uma mensagem amigável.
 
---
 
### CT04 — ID inexistente (id=999999)
 
**Resultado esperado:** Comportamento adequado para ID não encontrado.
 
**Resultado obtido:** 200 OK — sistema redirecionou para o formulário de **Novo Medicamento** vazio, sem exibir mensagem de erro ao usuário.
 
**Status:** ✅ Aprovado — **Observação:** o comportamento de redirecionar para o formulário de novo medicamento quando o ID não existe pode causar confusão ao usuário, pois não indica que o medicamento buscado não foi encontrado.
 
---
 
### Resumo dos Resultados
 
| Total de Testes | Aprovados | Reprovados |
| --------------- | --------- | ---------- |
| 4               | 4         | 0          |
 
### Conclusão
 
Os 4 casos de teste foram executados com sucesso. O endpoint `/medicamentos/editar` funciona corretamente para IDs válidos, carregando o formulário de edição. Para entradas inválidas (vazio e não numérico), o sistema retorna erro 500 sem tratamento amigável — indicando oportunidade de melhoria no tratamento de exceções. Para IDs inexistentes, o sistema redireciona para o formulário de novo medicamento sem notificar o usuário.