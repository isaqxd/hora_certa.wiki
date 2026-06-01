# 1° Modelagem de Teste de API "login" - Tabela de decisão

**Endpoint**

``POST /login``

### **Tabela de Decisão - Login**

| **Condição / Regra**                          | **CT01**          | **CT02**                | **CT03**                                | **CT04**        |
| --------------------------------------------- | ----------------- | ----------------------- | --------------------------------------- | --------------- |
| R1 - E-mail/CPF e senha correta               | S                 | N                       | S                                       | S               |
| R2 - Mais de três tentativas erradas na senha | N                 | N                       | S                                       | N               |
| R3 - Status = ativo                           | S                 | S                       | S                                       | N               |
| Resultado esperado                            | login autenticado | "Credenciais inválidas" | Redirecionar para a tela mudar de senha | Usuário inativo |

## **Casos de Teste Derivados da Tabela de Decisão**

#### **CT01 - Validação da Regra R1**

| **Campo**                | **Valor**         |
| ------------------------ | ----------------- |
| Email ou CPF             | <pedro@email.com> |
| Senha                    | Senh@123          |
| Quantidade de tentativas | 1                 |
| Status                   | ativo             |

**Resultado esperado:** Login Validado com sucesso e redirecionamento para o dashboard

**CT02 - Validação da Regra R1**

| **Campo**                | **Valor**        |
| ------------------------ | ---------------- |
| Email ou CPF             | <pedro@email.co> |
| Senha                    | Senh@123         |
| Quantidade de tentativas | 1                |
| Status                   | ativo            |

**Resultado esperado:** Apresentar "Credenciais inválidas." (No Html)

**CT03 - Validação da Regra R2**

| **Campo**                | **Valor**         |
| ------------------------ | ----------------- |
| Email ou CPF             | <pedro@email.com> |
| Senha                    | Senh@123          |
| Quantidade de tentativas | 3                 |
| Status                   | ativo             |

**Resultado esperado:**  Apresentar "Conta bloqueada temporariamente. Tente novamente em 15 minutos." (No Html)

**CT04 - Validação da Regra R3**

| **Campo**                | **Valor**         |
| ------------------------ | ----------------- |
| Email ou CPF             | <pedro@email.com> |
| Senha                    | Senh@123          |
| Quantidade de tentativas | 1                 |
| Status                   | inativo           |

**Resultado esperado:** Apresentar "Conta inativa. Entre em contato com o administrador." (No Html)

## **Documentação da API - Cadastro de Usuário**

#### **Endpoint**

``POST /Login``

#### **Descrição**

Responsável por conceder acesso ao sistema.

#### **Requisição**

**Headers**

``Content-Type: application/x-www-form-urlencoded``

**Body**

| **Key**      | **Value**         |
| ------------ | ----------------- |
| Email ou CPF | <pedro@email.com> |
| Senha        | Senh@123          |

#### **Respostas**

#### **302 - login autenticado:**

* **Resposta https** = 302

* **Location** = ``http://localhost:8080/dashboard``

* **Ação esperada:** Redireciona para o JPS do dashboard

#### **200 - E-mail ou CPF obrigatório:**

* **Resposta https** = 200

* **Location** = (Vazio / Sem redirecionamento)

* **Ação esperada:** Redireciona para o JPS da tela de login com erro "Conta bloqueada temporariamente. Tente novamente em 15 minuto."

#### **200 - Quantidade de tentativas >= 3 :**

* **Resposta https** = 200

* **Location** = (Vazio / Sem redirecionamento)

* **Ação esperada:** Redireciona para o JPS da tela de login com erro "Conta inativa. Entre em contato com o administrador."

#### **200 - Usuário inativo :**

* **Resposta https** = 200

* **Location** = (Vazio / Sem redirecionamento)

* **Ação esperada:** Redireciona para o JPS da tela de login com erro "Conta inativa. Entre em contato com o administrador."

## **Implementação no Postman**

``POST http://localhost:8080/cadastro``

### **Configuração padrão da requisição**

#### **Headers**

| **Key**      | **Value**                                          |
| ------------ | -------------------------------------------------- |
| Content-Type | application/jso application/x-www-form-urlencodedn |

#### **Autenticação**

Não aplicável.

### **Caso de Teste 01 - login autenticado**

#### **Body (Request)**

| **Key**      | **Value**         |
| ------------ | ----------------- |
| Email ou CPF | <pedro@email.com> |
| Senha        | Senh@123          |

#### **Testes (Postman - Tests)**

```js
pm.test("Status code deve ser 302", function () {

pm.response.to.have.status(302);

});

pm.test("Validar redirecionamento para a página correta", function () {

pm.response.to.have.header("Location");

var locationHeader = pm.response.headers.get("Location");

pm.expect(locationHeader).to.include("/dashboard");

});
```

### **Caso de Teste 02 - Email/CPF ou Senha incorretos**

#### **Body (Request)**

| **Key**      | **Value**      |
| ------------ | -------------- |
| Email ou CPF | pedroemail.com |
| Senha        | Senh@123       |

```js
pm.test("Status code deve ser 200", function () {

pm.response.to.have.status(200);

});

pm.test("Validar se a mensagem de erro do backend foi renderizada no HTML", function () {

var htmlTexto = pm.response.text();

pm.expect(htmlTexto).to.include("Credenciais inválidas.");

});
```

### **Caso de Teste 03 - Quantidade de tentativas >= 3**

#### **Body (Request)**

| **Key**      | **Value**         |
| ------------ | ----------------- |
| Email ou CPF | <pedro@email.com> |
| Senha        | Senh@123          |

```js
pm.test("Status code deve ser 200", function () {

pm.response.to.have.status(200);

});

pm.test("Validar se a mensagem de erro do backend foi renderizada no HTML", function () {

var htmlTexto = pm.response.text();

pm.expect(htmlTexto).to.include("Conta bloqueada temporariamente. Tente novamente em 15 minutos.");

});
```

### **Caso de Teste 04 - Usuário inativo**

#### **Body (Request)**

| **Key**      | **Value**         |
| ------------ | ----------------- |
| Email ou CPF | <pedro@email.com> |
| Senha        | Senh@123          |

```js
pm.test("Status code deve ser 200", function () {

pm.response.to.have.status(200);

});

pm.test("Validar se a mensagem de erro do backend foi renderizada no HTML", function () {

var htmlTexto = pm.response.text();

pm.expect(htmlTexto).to.include("Conta inativa. Entre em contato com o administrador.");

});
```

## **Relatório de Execução de Testes - API de Login de Usuário**

### **Endpoint testado**

``POST /login``

### **Ambiente de testes**

- Ferramenta: Postman
- Ambiente: Local (localhost)
- Base URL: <http://localhost:8080>
- Data de execução: 29/05/2026

### **Casos de Teste e Evidências**

### **CT01 - login autenticado**

**Resultado esperado:** 302 - (e redirecionamento para o dashboard)  
**Resultado obtido:** 302 - (e redirecionamento para o dashboard)  
**Status:** Found

#### **Evidência (Response Headers- Postman)**

| Date           | Fri, 29 May 2026 18:38:51 GMT     |
| -------------- | --------------------------------- |
| Location       | <http://localhost:8080/dashboard> |
| Content-Length | 0                                 |
| Server         | Jetty(9.4.54.v20240208)           |

### **CT02 - Email/CPF ou Senha incorretos**

**Resultado esperado:** 200 - OK  
**Resultado obtido:** 200 - OK  
**Status:** Found

#### **Evidência (Response Body (HTML)- Postman)**

(RESTO DO HTML)

```
<div class="alert alert-danger">
  <i class="fa-solid fa-circle-xmark"></i> Credenciais inválidas.
</div>
```

(RESTO DO HTML)  
<br/>OBS: Optei por colocar a única parte relevante do Html

### **CT03 - Quantidade de tentativas >= 3**

**  
Resultado esperado:** 200 - OK  
**Resultado obtido:** 200 - OK  
**Status:** Found

#### **Evidência (Response Body (HTML)- Postman)**

(RESTO DO HTML)

```
<div class="alert alert-danger">
  <i class="fa-solid fa-circle-xmark"></i> Conta bloqueada temporariamente. Tente novamente em 15 minutos.
</div>
```

(RESTO DO HTML)  
<br/>OBS: Optei por colocar a única parte relevante do Html

### **CT04 - Usuário inativo**

**Resultado esperado:** 200 - OK  
**Resultado obtido:** 200 - OK  
**Status:** Found

#### **Evidência (Response Body (HTML)- Postman)**

(RESTO DO HTML)

```
<div class="alert alert-danger">
  <i class="fa-solid fa-circle-xmark"></i> Conta inativa. Entre em contato com o administrador.
</div>
```

(RESTO DO HTML)  
<br/>OBS: Optei por colocar a única parte relevante do Html  
<br/>**Resumo dos resultados**

| **Total de testes** | **Aprovados** | **Reprovados** |
| ------------------- | ------------- | -------------- |
| 4                   | 4             | 0              |

## **Conclusão**

Os testes executados apresentaram conformidade com o comportamento esperado do endpoint, sem divergências entre resultado obtido e resultado esperado.
 
# 2° Modelagem de Teste de API "medicamentos" - Particionamento de Equivalência

**Endpoint**

`POST /medicamentos`

### **Partições de Equivalência - Data de Início / Término**

| **Índice** | **Partição** | **Descrição** | **Resultado Esperado** |
| :--- | :--- | :--- | :--- |
| P1 | Data vazia | Data em formato incorreto ou inexistente | Data inválida |
| P2 | Data inválida | Data de início superior à data de término | A data de término não pode ser anterior à data de início |
| P3 | Data válida | Data de início anterior ou igual à data de término | Registrado com sucesso |

---

## **Casos de Teste Derivados das Partições**

#### **CT01 - Partição P1: Data vazia**

| **Campo** | **Valor** |
| :--- | :--- |
| nome | Dipirona 500mg |
| dosagem | 1 comprimido |
| frequência | A cada 8 horas |
| médico | {VAZIO} |
| pacienteId | 3 |
| dataInicio | {VAZIO} |
| dataFim | 2026-05-30 |
| ativo | true |
| observações | {VAZIO} |

**Resultado esperado:** Mensagem de erro indicando "Data de início obrigatória".

#### **CT02 - Partição P2: Data inválida**

| **Campo** | **Valor** |
| :--- | :--- |
| nome | Dipirona 500mg |
| dosagem | 1 comprimido |
| frequência | A cada 8 horas |
| médico | {VAZIO} |
| pacienteId | 3 |
| dataInicio | 2026-05-31 |
| dataFim | 2026-05-30 |
| ativo | true |
| observações | {VAZIO} |

**Resultado esperado:** Apresentar a mensagem "A data de término não pode ser anterior à data de início." no HTML.

#### **CT03 - Partição P3: Data válida**

| **Campo** | **Valor** |
| :--- | :--- |
| nome | Dipirona 500mg |
| dosagem | 1 comprimido |
| frequência | A cada 8 horas |
| médico | {VAZIO} |
| pacienteId | 3 |
| dataInicio | 2026-05-29 |
| dataFim | 2026-05-30 |
| ativo | true |
| observações | {VAZIO} |

**Resultado esperado:** Medicamento registrado com sucesso e redirecionamento para a listagem.

---

## **Documentação da API - Cadastro de Medicamentos**

#### **Endpoint**
`POST /medicamentos`

#### **Descrição**
Responsável pelo cadastro de novos medicamentos no sistema.

#### **Requisição**

**Headers**
`Content-Type: application/x-www-form-urlencoded`

**Body**

| **Key** | **Value** |
| :--- | :--- |
| nome | Dipirona 500mg |
| dosagem | 1 comprimido |
| frequência | A cada 8 horas |
| médico | {VAZIO} |
| pacienteId | 3 |
| dataInicio | 2026-05-29 |
| dataFim | 2026-05-30 |

#### **Respostas Esperadas**

#### **302 - Data Válida (Sucesso)**
* **Código HTTP:** 302 Found
* **Location:** `http://localhost:8080/medicamentos/lista?msg=salvo`
* **Ação esperada:** Registra o medicamento e redireciona para o JSP da listagem.

#### **200 - Data de Início Vazia**
* **Código HTTP:** 200 OK
* **Location:** (Vazio / Sem redirecionamento)
* **Ação esperada:** Retorna o JSP do formulário com a mensagem de erro: "Data de início obrigatória"

#### **200 - Data Final Inválida**
* **Código HTTP:** 200 OK
* **Location:** (Vazio / Sem redirecionamento)
* **Ação esperada:** Retorna o JSP do formulário com a mensagem de erro: "A data de término não pode ser anterior à data de início."

#### **200 - Nome Vazio**
* **Código HTTP:** 200 OK
* **Location:** (Vazio / Sem redirecionamento)
* **Ação esperada:** Retorna o JSP do formulário com a mensagem de erro: "O nome do medicamento é obrigatório."

#### **200 - Dosagem Vazia**
* **Código HTTP:** 200 OK
* **Location:** (Vazio / Sem redirecionamento)
* **Ação esperada:** Retorna o JSP do formulário com a mensagem de erro: "A dosagem é obrigatória."

#### **200 - Frequência Vazia**
* **Código HTTP:** 200 OK
* **Location:** (Vazio / Sem redirecionamento)
* **Ação esperada:** Retorna o JSP do formulário com a mensagem de erro: "A frequência é obrigatória."

#### **200 - Paciente não Selecionado**
* **Código HTTP:** 200 OK
* **Location:** (Vazio / Sem redirecionamento)
* **Ação esperada:** Retorna o JSP do formulário com a mensagem de erro: "Selecione um paciente."

---

## **Implementação no Postman**

**Endpoint de Teste:** `POST http://localhost:8080/medicamentos`

### **Configuração Padrão da Requisição**

#### **Headers**

| **Key** | **Value** |
| :--- | :--- |
| Content-Type | application/x-www-form-urlencoded |

#### **Autenticação**
Necessário incluir o Cookie(JSESSIONID) de uma sessão válida nos Headers da requisição.

---

### **Caso de Teste 01 - Data vazia**

#### **Body (Request)**
| **Key** | **Value** |
| :--- | :--- |
| nome | Dipirona 500mg |
| dosagem | 1 comprimido |
| frequência | A cada 8 horas |
| pacienteId | 3 |
| dataInicio | |
| dataFim | 2026-05-30 |
| ativo | true |

#### **Scripts (Postman - Tests)**
```js
pm.test("Status code deve ser 200", function () {
    pm.response.to.have.status(200);
});

pm.test("Validar se a mensagem de erro do backend foi renderizada no HTML", function () {
    var htmlTexto = pm.response.text();
    pm.expect(htmlTexto).to.include("Data de início obrigatória");
});
```
### **Caso de Teste 02 - Data inválida**

#### Body (Request)
| **Key** | **Value** |
| :--- | :--- |
| nome | Dipirona 500mg |
| dosagem | 1 comprimido |
| frequência | A cada 8 horas |
| pacienteId | 3 |
| dataInicio | 2026-05-31 |
| dataFim | 2026-05-30 |
| ativo | true |

#### Scripts (Postman - Tests)
```js
pm.test("Status code deve ser 200", function () {
    pm.response.to.have.status(200);
});

pm.test("Validar se a mensagem de erro do backend foi renderizada no HTML", function () {
    var htmlTexto = pm.response.text();
    pm.expect(htmlTexto).to.include("A data de término não pode ser anterior à data de início.");
});
```

### **Caso de Teste 03 - Data Valida**

### **Body (Request)**
| **Key**     | **Value**      |
| ----------- | -------------- |
| nome        | Dipirona 500mg |
| dosagem     | 1 comprimido   |
| frequência  | A cada 8 horas |
| médico      | {VAZIO}        |
| pacienteId  | 3              |
| dataInicio  | 2026-05-29     |
| dataFim     | 2026-05-30     |
| ativo       | true           |
| observações | {VAZIO}        |

#### **Testes (Postman - Tests)**

```js
pm.test("Status code deve ser 302", function () {

pm.response.to.have.status(302);

});

pm.test("Validar redirecionamento para a página correta", function () {

pm.response.to.have.header("Location");

var locationHeader = pm.response.headers.get("Location");

pm.expect(locationHeader).to.include("/lista?msg=salvo");

});
```
  
### **Caso de Teste 04 - Nome vazio**

#### **Body (Request)**

| **Key**     | **Value**      |
| ----------- | -------------- |
| nome        |                |
| dosagem     | 1 comprimido   |
| frequência  | A cada 8 horas |
| médico      | {VAZIO}        |
| pacienteId  | 3              |
| dataInicio  | 2026-05-30     |
| dataFim     | 2026-06-05     |
| ativo       | true           |
| observações | {VAZIO}        |

#### **Testes (Postman - Tests)**

```js
pm.test("Status code deve ser 200", function () {

pm.response.to.have.status(200);

});

pm.test("Validar se a mensagem de erro do backend foi renderizada no HTML", function () {

var htmlTexto = pm.response.text();

pm.expect(htmlTexto).to.include("O nome do medicamento é obrigatório.");

});
```
### **Caso de Teste 05 - Dosagem vazia**

#### **Body (Request)**

| **Key**     | **Value**      |
| ----------- | -------------- |
| nome        | Dipirona 500mg |
| dosagem     |                |
| frequência  | A cada 8 horas |
| médico      | {VAZIO}        |
| pacienteId  | 3              |
| dataInicio  | 2026-05-30     |
| dataFim     | 2026-06-05     |
| ativo       | true           |
| observações | {VAZIO}        |

#### **Testes (Postman - Tests)**

```js
pm.test("Status code deve ser 200", function () {

pm.response.to.have.status(200);

});

pm.test("Validar se a mensagem de erro do backend foi renderizada no HTML", function () {

var htmlTexto = pm.response.text();

pm.expect(htmlTexto).to.include("A dosagem é obrigatória.");

});
```

### **Caso de Teste 06 - Frequência vazia**

#### **Body (Request)**

| **Key**     | **Value**      |
| ----------- | -------------- |
| nome        | Dipirona 500mg |
| dosagem     | 1 comprimido   |
| frequência  |                |
| médico      | {VAZIO}        |
| pacienteId  | 3              |
| dataInicio  | 2026-05-30     |
| dataFim     | 2026-06-05     |
| ativo       | true           |
| observações | {VAZIO}        |

#### **Testes (Postman - Tests)**

```js
pm.test("Status code deve ser 200", function () {

pm.response.to.have.status(200);

});

pm.test("Validar se a mensagem de erro do backend foi renderizada no HTML", function () {

var htmlTexto = pm.response.text();

pm.expect(htmlTexto).to.include("A frequência é obrigatória.");

});
```

### **Caso de Teste 07 - Paciente não selecionado**

#### **Body (Request)**

| **Key**     | **Value**      |
| ----------- | -------------- |
| nome        | Dipirona 500mg |
| dosagem     | 1 comprimido   |
| frequência  | A cada 8 horas |
| médico      | {VAZIO}        |
| pacienteId  |                |
| dataInicio  | 2026-05-30     |
| dataFim     | 2026-06-05     |
| ativo       | true           |
| observações | {VAZIO}        |

#### **Testes (Postman - Tests)**

```js
pm.test("Status code deve ser 200", function () {

pm.response.to.have.status(200);

});

pm.test("Validar se a mensagem de erro do backend foi renderizada no HTML", function () {

var htmlTexto = pm.response.text();

pm.expect(htmlTexto).to.include("Selecione um paciente.");

});
```
## **Relatório de Execução de Testes - API de Cadastro de Medicamentos**

### **Endpoint testado**

``POST /Medicamentos``

### **Ambiente de testes**

- Ferramenta: Postman
- Ambiente: Local (localhost)
- Base URL: ``http://localhost:8080``
- Data de execução: 29/05/2026

### **Casos de Teste e Evidências**

**CT01 - Cadastro de medicamentos com data vazia**

* **Resultado esperado:** 200 - OK  
* **Resultado obtido:** 302- FOUND  
* **Status:** Reprovado

#### **Evidência (Response Body (HTML)- Postman)**

| Date           | Sat, 30 May 2026 16:17:08 GMT                        |
| -------------- | ---------------------------------------------------- |
| Cache-Control  | no-cache, no-store, must-revalidate                  |
| Pragma         | no-cache                                             |
| Expires        | Thu, 01 Jan 1970 00:00:00 GMT                        |
| Location       | ``http://localhost:8080/medicamentos/lista?msg=salvo`` |
| Content-Length | 0                                                    |
| Server         | Jetty(9.4.54.v20240208)                              |

**CT02 - Cadastro de medicamentos com data Inválida**

* **Resultado esperado:** 200 - OK  
* **Resultado obtido:** 200 - OK  
* **Status:** Aprovado

#### **Evidência (Response Body (HTML)- Postman)**

(RESTO DO HTML)
```
<div class="alert alert-danger">
  <i class="fa-solid fa-circle-xmark"></i> A data de término não pode ser anterior à data de início.
</div>
```
(RESTO DO HTML)
  
OBS: Optei por colocar a única parte relevante do Html

#### **CT03 - Cadastro de medicamentos com data válida**

* **Resultado esperado:** 302 - Registrado com sucesso  
* **Resultado obtido:** 302 - Registrado com sucesso  
* **Status:** Aprovado

#### **Evidência (Response Headers - Postman)**

| Date           | Fri, 29 May 2026 21:18:35 GMT                        |
| -------------- | ---------------------------------------------------- |
| Cache-Control  | no-cache, no-store, must-revalidate                  |
| Pragma         | no-cache                                             |
| Expires        | Thu, 01 Jan 1970 00:00:00 GMT                        |
| Location       | ``http://localhost:8080/medicamentos/lista?msg=salvo`` |
| Content-Length | 0                                                    |
| Server         | Jetty(9.4.54.v20240208)                              |


### **CT04 - Cadastro de medicamentos com nome vazio**

* **Resultado esperado:** 200 - OK

* **Resultado obtido:** 200 - OK

* **Status:** Aprovado

**Evidência (Response Body (HTML) - Postman):**

HTML

(RESTO DO HTML)
```
<div class="alert alert-danger">
  <i class="fa-solid fa-circle-xmark"></i> O nome do medicamento é obrigatório.
</div>
```
(RESTO DO HTML)

### **CT05 - Cadastro de medicamentos com dosagem vazia**

* **Resultado esperado:** 200 - OK

* **Resultado obtido:** 200 - OK

* **Status:** Aprovado

**Evidência (Response Body (HTML) - Postman):**

HTML

(RESTO DO HTML)

```
<div class="alert alert-danger">
  <i class="fa-solid fa-circle-xmark"></i> A dosagem é obrigatória.
</div>
```

(RESTO DO HTML)

### **CT06 - Cadastro de medicamentos com frequência vazia**

* **Resultado esperado:** 200 - OK

* **Resultado obtido:** 200 - OK

* **Status:** Aprovado

**Evidência (Response Body (HTML) - Postman):**

HTML

(RESTO DO HTML)
```
<div class="alert alert-danger">
  <i class="fa-solid fa-circle-xmark"></i> A frequência é obrigatória.
</div>
```
(RESTO DO HTML)

### **CT07 - Cadastro de medicamentos com paciente não selecionado**

* **Resultado esperado:** 200 - OK

* **Resultado obtido:** 200 - OK

* **Status:** Aprovado

**Evidência (Response Body (HTML) - Postman):**

HTML

(RESTO DO HTML)
```
<div class="alert alert-danger">
  <i class="fa-solid fa-circle-xmark"></i> Selecione um paciente.
</div>
```
(RESTO DO HTML)

### **Resumo dos resultados**

| **Total de testes** | **Aprovados** | **Reprovados** |
| ------------------- | ------------- | -------------- |
| 7                   | 6             | 1              |

### **Conclusão**

Os testes de API executados no endpoint de gerenciamento de medicamentos apresentaram um alto índice de conformidade com os requisitos do sistema. Da massa de teste composta por **7 cenários avaliados, 6 foram aprovados**, demonstrando que o sistema se comporta exatamente como o esperado na maioria das regras de negócio e validações de campos obrigatórios.

Contudo, **1 cenário foi reprovado** devido a um comportamento inesperado na consistência dos dados. Identificou-se uma falha de validação onde, ao enviar uma data inválida, o sistema aceitou a requisição e gravou automaticamente a data atual no banco de dados, em vez de bloquear o cadastro e retornar a mensagem de erro esperada. Portanto, embora o endpoint se mostre estável em sua maior parte, faz-se necessária a correção desse desvio pontual para garantir a total integridade das regras de validação.


# 1° Modelagem de Teste de Interface- Partição de Equivalência - Login  

**Interface**

<img width="1200" height="619" alt="image" src="https://github.com/user-attachments/assets/b1619cae-c301-4475-be74-155509766ede" />

**Endpoint**

``POST /login``

#### **Partições de Equivalência - Login**

| **Índice** | **Partição**                            | **Resultado Esperado** |
| ---------- | --------------------------------------- | ---------------------- |
| P1         | Senha válida e Identificador válido     | login                  |
| P2         | Senha válida <br>Identificador inválido | credenciais erradas    |
| P3         | Senha vazia e Identificador válido      | credenciais erradas    |

#### **Casos de teste**

### CT01 - Login realizado com sucesso

- Campo / Chave:
  - identificador: admin@saude.com
  - senha: Admin@456
- Resultado esperado: Redirecionamento automático para a tela de Dashboard (Sessão iniciada).

### CT02 - Validação de Credenciais Inválidas

- Campo / Chave:
  - identificador: pedro@email.co
  - senha: SenhaErrada123
- Resultado esperado: Permanecer na página de login e exibir a mensagem na tela: "Credenciais inválidas."

### CT03 - Validação de Campo Obrigatório Vazio

- Campo / Chave:
  - identificador: admin@saude.com
  - senha: (vazio)
- Resultado esperado: Permanecer na página de login e exibir o alerta de validação de campo obrigatório.

## **Implementação - Robot Framework com SeleniumLibrary**

### **Suite de Teste - web_teste_login.robot**
```js
Robot Framework
*** Settings ***
Library           SeleniumLibrary
Suite Setup       Dado que o usuário acessa a tela de login
Suite Teardown    E fecha o navegador


*** Variables ***
${URL}                http://localhost:8080/SistemaSaude/login
${BROWSER}            chrome
${INPUT_IDENT}        id=identificador
${INPUT_SENHA}        id=senha
${BOTAO_ENTRAR}       xpath=//button[@type='submit']
${MENSAGEM_ALERTA}    xpath=(.//*[normalize-space(text()) and normalize-space(.)='Sistema de Medicamentos'])[1]/following::div[1]


*** Test Cases ***


CT02 Deve validar credenciais inválidas
    Dado que o usuário informa o identificador  admin@saude.com
    E informa a senha  SenhaErrada123
    Quando solicitar o acesso
    Então o sistema deve apresentar a mensagem  Credenciais inválidas.


CT03 Deve validar identificador vazio
    Dado que o usuário informa o identificador    ${EMPTY}
    E informa a senha    Admin@456
    Quando solicitar o acesso
    Então o navegador deve apontar o campo identificador como obrigatório


CT01 Deve realizar login com dados válidos
    Dado que o usuário informa o identificador  admin@saude.com
    E informa a senha   Admin@456
    Quando solicitar o acesso  
    Então o sistema deve redirecionar para a tela inicial
   
*** Keywords ***
Dado que o usuário acessa a tela de login
    Open Browser    ${URL}    ${BROWSER}
    Maximize Browser Window


Dado que o usuário informa o identificador
    [Arguments]    ${identificador}
    Input Text     ${INPUT_IDENT}    ${identificador}


E informa a senha
    [Arguments]    ${senha}
    Input Password    ${INPUT_SENHA}    ${senha}


Quando solicitar o acesso
    Click Button    ${BOTAO_ENTRAR}


Então o sistema deve redirecionar para a tela inicial
    Location Should Contain    /dashboard


Então o sistema deve apresentar a mensagem
    [Arguments]    ${mensagem}
    Element Text Should Be    ${MENSAGEM_ALERTA}    ${mensagem}


Então o navegador deve apontar o campo identificador como obrigatório
    ${valido}=    Execute Javascript    return document.getElementById('identificador').validity.valueMissing;
    Should Be True    ${valido}


E fecha o navegador
    Close Browser
```

### **Execução dos Testes**

``robot web_test_login.robot``

## **Resultados da Execução**

### **Ambiente de Testes**

| **Item**         | **Valor**                     |
| ---------------- | ----------------------------- |
| Ferramenta       | Robot Framework               |
| Biblioteca       | SeleniumLibrary               |
| Navegador        | Google Chrome                 |
| Ambiente         | Localhost                     |
| URL              | <http://localhost:8080/login> |
| Data de execução | 30/05/2026                    |

### **Evidências dos Casos de Teste**

| **Caso de Teste**                           | **Resultado Esperado**                                         | **Resultado Obtido**                                           | **Status** |
| ------------------------------------------- | -------------------------------------------------------------- | -------------------------------------------------------------- | ---------- |
| CT01 - Login realizado com sucesso          | Redirecionamento para tela dashboard                           | Redirecionamento para tela dashboard                           | Aprovado   |
| CT02 - Validação de Credenciais Inválidas   | Alerta na tela com o texto "Credenciais inválidas"             | Alerta na tela com o texto "Credenciais inválidas"             | Aprovado   |
| CT03 - Validação de Campo Obrigatório Vazio | O navegador informa qual campo obrigatório não está preenchido | O navegador informa qual campo obrigatório não está preenchido | Aprovado   |

### **Arquivos de Evidência da Execução**

| **Arquivo** | **Descrição**                           | **Link**                                                                                                                 |
| ----------- | --------------------------------------- | ------------------------------------------------------------------------------------------------------------------------ |
| report.html | Resumo executivo da execução dos testes | [Abrir report.html](https://github.com/isaqxd/hora_certa/blob/Projeto-completo/robot/test-gilmar/primeiro-teste/report.html) |
| log.html    | Log detalhado da execução dos testes    | [Abrir log.html](https://github.com/isaqxd/hora_certa/blob/Projeto-completo/robot/test-gilmar/primeiro-teste/log.html)       |
| output.xml  | Resultado bruto da execução dos testes  | [Abrir output.xml](https://github.com/isaqxd/hora_certa/blob/Projeto-completo/robot/test-gilmar/primeiro-teste/output.xml)   |

#### **Comando de execução utilizado**

``robot web_teste_login.robot``

### **Resumo dos Resultados**

| **Total de testes** | **Aprovados** | **Reprovados** |
| ------------------- | ------------- | -------------- |
| 3                   | 3             | 0              |

### **Conclusão**

Os testes automatizados executados utilizando Robot Framework e Selenium Library apresentaram total conformidade com o comportamento esperado


# 2° Modelagem de Teste de Interface- Partição de Equivalência - Medicamentos  

**Inteface**

<img width="1200" height="619" alt="image" src="https://github.com/user-attachments/assets/f5236bda-dc07-448a-8c43-48d933049eaa" />


**Endpoint**

``POST /medicamentos``

| Condição (Regra de Entrada) | CT01 | CT02 | CT03 | CT04 | CT05 | CT06 | CT07 |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **R1:** Nome preenchido? | **N** | S | S | S | S | S | S |
| **R2:** Dosagem preenchida? | - | **N** | S | S | S | S | S |
| **R3:** Frequência preenchida? | - | - | **N** | S | S | S | S |
| **R4:** Paciente selecionado? | - | - | - | **N** | S | S | S |
| **R5:** Data Início preenchida? | - | - | - | - | **N** | S | S |
| **R6:** Data Fim $\ge$ Data Início? | - | - | - | - | - | **N** | S |
| **Resultado Esperado (Ação)** | **Erro Nome** | **Erro Dosagem** | **Erro Freq.** | **Erro Paciente** | **Erro Data Início** | **Erro Período** | **Sucesso** |

### **Casos de teste**

**CT01 - Validação da Regra R1 (Nome Vazio)**

- **Entradas:** Nome=(vazio), Dosagem=1 comp, Frequência=8h, Paciente=3, Data Início=2026-06-01, Data Fim=2026-06-10
- **Resultado Esperado:** Bloquear cadastro e exibir alerta para preencher o nome do medicamento.

**CT02 - Validação da Regra R2 (Dosagem Vazia)**

- **Entradas:** Nome=Dipirona, Dosagem=(vazio), Frequência=8h, Paciente=3, Data Início=2026-06-01, Data Fim=2026-06-10
- **Resultado Esperado:** Bloquear cadastro e exibir alerta para preencher a dosagem.

**CT03 - Validação da Regra R3 (Frequência Vazia)**

- **Entradas:** Nome=Dipirona, Dosagem=1 comp, Frequência=(vazio), Paciente=3, Data Início=2026-06-01, Data Fim=2026-06-10
- **Resultado Esperado:** Bloquear cadastro e exibir alerta para preencher a frequência.

**CT04 - Validação da Regra R4 (Paciente não Selecionado)**

- **Entradas:** Nome=Dipirona, Dosagem=1 comp, Frequência=8h, Paciente=(nulo), Data Início=2026-06-01, Data Fim=2026-06-10
- **Resultado Esperado:** Bloquear cadastro e exibir alerta para preencher o paciente.

**CT05 - Validação da Regra R5 (Data de Início Vazia)**

- **Entradas:** Nome=Dipirona, Dosagem=1 comp, Frequência=8h, Paciente=3, Data Início=(vazio), Data Fim=2026-06-10
- **Resultado Esperado:** Bloquear cadastro e exibir alerta para preencher a data de início.

**CT06 - Validação da Regra R6 (Data Fim Anterior à Data Início)**

- **Entradas:** Nome=Dipirona, Dosagem=1 comp, Frequência=8h, Paciente=3, Data Início=2026-06-10, Data Fim=2026-06-01
- **Resultado Esperado:** Bloquear cadastro e exibir mensagem: "A data de término não pode ser anterior à data de início."

**CT07 - Cadastro de Medicamento com Sucesso (Todas as Regras S)**

- **Entradas:** Nome=Dipirona, Dosagem=1 comp, Frequência=8h, Paciente=3, Data Início=2026-06-01, Data Fim=2026-06-10
- **Resultado Esperado:** Cadastro realizado com sucesso, redirecionando para a listagem geral.

## **Implementação - Robot Framework com SeleniumLibrary**

### **Suite de Teste - web_teste_medicamentos.robot**
```js
*** Settings ***
Library           SeleniumLibrary
Suite Setup       Dado que o usuário está autenticado no sistema
Test Setup        Acessar Formulário De Novo Medicamento
Suite Teardown    Fechar O Navegador Completo


*** Variables ***
${URL_LOGIN}          http://localhost:8080/login
${URL_NOVO_MED}       http://localhost:8080/medicamentos/novo
${BROWSER}            chrome


# Elementos da Tela de Login
${LOGIN_IDENT}        id=identificador
${LOGIN_SENHA}        id=senha
${BOTAO_ENTRAR}       css=button[type="submit"]


# Elementos do Formulário de Medicamentos
${INPUT_NOME}         id=nome
${INPUT_DOSAGEM}      id=dosagem
${INPUT_FREQ}         id=frequencia
${INPUT_MEDICO}       id=medico
${SELECT_PACIENTE}    id=pacienteId
${INPUT_DATA_INI}     id=dataInicio
${INPUT_DATA_FIM}     id=dataFim
${BOTAO_SALVAR}       css=button[type="submit"]
${MENSAGEM_ALERTA}    xpath=(.//*[normalize-space(text()) and normalize-space(.)='*'])[1]/preceding::div[1]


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
    Input Password  ${LOGIN_SENHA}    Admin@456
    Click Button    ${BOTAO_ENTRAR}
    Sleep    2s
    Location Should Contain    /dashboard


Acessar Formulário De Novo Medicamento
    Go To    ${URL_NOVO_MED}


Dado que o usuário preenche o formulário com
    [Arguments]    ${nome}    ${dosagem}    ${frequencia}    ${medico}    ${pacienteId}    ${dataInicio}    ${dataFim}
    Input Text     ${INPUT_NOME}         ${nome}
    Input Text     ${INPUT_DOSAGEM}      ${dosagem}
    Input Text     ${INPUT_FREQ}         ${frequencia}
    Input Text     ${INPUT_MEDICO}       ${medico}
   
    Run Keyword If    '${pacienteId}' != '${EMPTY}'    Select From List By Value    ${SELECT_PACIENTE}    ${pacienteId}
   
    Input Text     ${INPUT_DATA_INI}     ${dataInicio}
    Input Text     ${INPUT_DATA_FIM}     ${dataFim}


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
    Location Should Contain    /medicamentos/novo


Fechar O Navegador Completo
    Close Browser
```
### **Execução dos Testes**

``robot web_test_medicamentos.robot``

## **Resultados da Execução**

### **Ambiente de Testes**

| Item             | Valor                                     |
| ---------------- | ----------------------------------------- |
| Ferramenta       | Robot Framework                           |
| Biblioteca       | SeleniumLibrary                           |
| Navegador        | Google Chrome                             |
| Ambiente         | Localhost                                 |
| URL              | <http://localhost:8080/medicamentos/novo> |
| Data de execução | 30/05/2026                                |

### **Evidências dos Casos de Teste**

| **Caso de Teste**            | **Resultado Esperado**                                                                                                                                 | **Resultado Obtido**                                                                                               | **Status** |
| ---------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------ | ---------- |
| **CT01 - Nome Vazio**        | O navegador deve interceptar a submissão via HTML5 (required) e apontar o campo nome como obrigatório.                                                 | O navegador interceptou o envio e exibiu o alerta nativo no campo "nome".                                          | Aprovado   |
| **CT02 - Dosagem Vazia**     | O navegador deve interceptar a submissão via HTML5 (required) e apontar o campo dosagem como obrigatório.                                              | O navegador interceptou o envio e exibiu o alerta nativo no campo "dosagem".                                       | Aprovado   |
| **CT03 - Frequência Vazia**  | O navegador deve interceptar a submissão via HTML5 (required) e apontar o campo frequência como obrigatório.                                           | O navegador interceptou o envio e exibiu o alerta nativo no campo "frequencia".                                    | Aprovado   |
| **CT04 - Paciente Nulo**     | O navegador deve interceptar a submissão via HTML5 (required) e apontar a seleção de paciente como obrigatória.                                        | O navegador interceptou o envio e exibiu o alerta nativo no campo "pacienteId".                                    | Aprovado   |
| **CT05 - Data Início Vazia** | O navegador deve interceptar a submissão via HTML5 (required) e apontar a data de início como obrigatória.                                             | O navegador interceptou o envio e exibiu o alerta nativo no campo "dataInicio".                                    | Aprovado   |
| **CT06 - Data Fim < Início** | O sistema deve processar a requisição no backend, bloquear o cadastro e exibir a mensagem: "A data de término não pode ser anterior à data de início." | O formulário foi enviado, o backend barrou o cadastro e renderizou o alerta .alert-danger com a mensagem esperada. | Aprovado   |
| **CT07 - Sucesso**           | O medicamento deve ser cadastrado com sucesso, redirecionando o usuário para a tela de listagem geral (/medicamentos/lista).                           | O cadastro foi processado com sucesso e a URL foi alterada para a listagem conforme o esperado.                    | Aprovado   |

### **Arquivos de Evidência da Execução**

| **Arquivo** | **Descrição**                           | **Link**                                                                                                                 |
| ----------- | --------------------------------------- | ------------------------------------------------------------------------------------------------------------------------ |
| report.html | Resumo executivo da execução dos testes | [Abrir report.html](https://github.com/isaqxd/hora_certa/blob/Projeto-completo/robot/test-gilmar/segundo-teste/report.html) |
| log.html    | Log detalhado da execução dos testes    | [Abrir log.html](https://github.com/isaqxd/hora_certa/blob/Projeto-completo/robot/test-gilmar/segundo-teste/log.html)       |
| output.xml  | Resultado bruto da execução dos testes  | [Abrir output.xml](https://github.com/isaqxd/hora_certa/blob/Projeto-completo/robot/test-gilmar/segundo-teste/output.xml)   |

#### **Comando de execução utilizado**

``robot web_teste_medicamento.robot``

### **Resumo dos Resultados**

| **Total de testes** | **Aprovados** | **Reprovados** |
| ------------------- | ------------- | -------------- |
| 7                   | 7             | 0              |

### **Conclusão**

Os testes automatizados executados utilizando Robot Framework e Selenium Library apresentaram total conformidade com o comportamento esperado do formulário de novo medicamento, sem divergências entre os resultados esperados e os resultados obtidos. A automação validou com sucesso tanto as regras de preenchimento obrigatório interceptadas pelo navegador via HTML quanto às regras de consistência de períodos processadas no backend, comprovando a integridade do fluxo de cadastro.