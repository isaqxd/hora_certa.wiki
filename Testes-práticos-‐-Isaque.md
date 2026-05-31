# (Particionamento de Equivalência): GET /dashboard

## Modelagem de Teste de API — Particionamento de Equivalência

**Endpoint:** **GET** `/dashboard`

### Partições de Equivalência — Controle de Acesso

  |Índice  | Partição         | Descrição                                          |  Resultado Esperado                            |
  |--------|------------------|----------------------------------------------------|------------------------------------------------|
  |P1      | Sessão Nula      | Usuário sem autenticação                           | Redirecionamento 302 para /login               |                                        
  |P2      | Sessão Válida    | Usuário autenticado com JSESSIONID válido          | Retorno 200 OK com Dashboard                   |
***

**Casos de Teste**
**CT01 — Partição P1: Sessão Nula**

**Requisição:**

GET `/dashboard`

**Resultado esperado:**

Redirecionamento HTTP 302 para a página de login.
***
**CT02 --- Partição P2: Sessão Válida**

**Requisição:**

GET `/dashboard`

Cookie:
JSESSIONID=xxxxxxxx

**Resultado esperado:**

Retorno HTTP 200 contendo o HTML do Dashboard.
***
# Documentação da API — Dashboard

**Endpoint:** GET `/dashboard`

**Descrição:** Valida o comportamento do AuthFilter responsável por
proteger o acesso ao Dashboard, permitindo apenas usuários autenticados.

## Requisição
**Headers**

Cookie: JSESSIONID=

**Respostas**

**302 Found** _Usuário não autenticado._

Header:

Location: /login

**200 OK**

Usuário autenticado.

Body:

HTML contendo a página Dashboard.
***

# Implementação no Postman

GET http://localhost:8080/dashboard

## Caso de Teste 01 — Sessão Nula

**Tests**
```javascript
pm.test("API 1 (Sessão Nula) - Deve barrar usuário anônimo com 302", function () {
   pm.response.to.have.status(302);

   const localRedirecionamento = pm.response.headers.get("Location");

   pm.expect(localRedirecionamento).to.include("/login");
});
```
## Caso de Teste 02 — Sessão Válida

**Tests**
```javascript
pm.test("API 1 (Sessão Ativa) - Deve permitir acesso com 200 OK", function () {

  pm.response.to.have.status(200);

  pm.expect(pm.response.text()).to.include("Dashboard");
});
```

# Relatório de Execução de Testes — API Dashboard

**Endpoint testado:** GET /dashboard

**Ambiente de testes:** Postman / Localhost

## Casos de Teste e Evidências

### CT01 — Sessão Nula

**Resultado esperado:**

Redirecionamento HTTP 302 para /login.

**Resultado obtido:**

302 Found

Location: /login

**Status:** Aprovado

### CT02 --- Sessão Válida

**Resultado esperado:**

Retorno 200 OK contendo Dashboard.

**Resultado obtido:**

200 OK

HTML contendo a página Dashboard.

**Status:** Aprovado

## Resumo dos Resultados
  | Total de Testes | Aprovados  | Reprovados |
  |-----------------|------------|------------|
  | 2               | 2          |  0         |


# Particionamento de Equivalência): POST /pacientes

## Modelagem de Teste de API — Particionamento de Equivalência

**Endpoint:** POST /pacientes

**Payload Format:** application/x-www-form-urlencoded

### Partições de Equivalência --- Regra de Negócio RdN01

  
  | Índice  | Partição      | Descrição                   | Resultado Esperado                                   |
  |---------|---------------|-----------------------------|------------------------------------------------------|
  | P1      | CPF Duplicado | CPF já existente no sistema |  Mensagem "CPF ou  e-mail já cadastrado no sistema." |

## Casos de Teste

### CT01 --- Partição P1: CPF já cadastrado

**Body (Form-Data):**

nome=Paciente Teste Repetido

email=teste@saude.com

cpf=000.000.000-00

tipo=PACIENTE

**Resultado esperado:**

Retorno 200 OK contendo mensagem de erro de CPF duplicado.

# Documentação da API --- Cadastro de Pacientes

**Endpoint:** POST /pacientes

**Descrição:** Valida a regra de negócio responsável por impedir o
cadastro de pacientes com CPF ou e-mail já existentes no sistema.

## Requisição

### Headers

Content-Type: application/x-www-form-urlencoded

### Body

  -----------------------------------------------------------------------
  Campo                               Tipo
  ----------------------------------- -----------------------------------
  nome                                string

  email                               string

  cpf                                 string

  tipo                                string
  -----------------------------------------------------------------------

## Respostas

### 200 OK

Body HTML contendo a mensagem:

CPF ou e-mail já cadastrado no sistema.

# Implementação no Postman

POST http://localhost:8080/pacientes

## Caso de Teste 01 --- CPF Duplicado

### Body (x-www-form-urlencoded)

nome: Paciente Teste Repetido

email: teste@saude.com

cpf: 000.000.000-00

tipo: PACIENTE

### Tests

    pm.test("API 2 (RdN01) - Deve tratar requisição e validar CPF duplicado no HTML", function () {

        pm.response.to.have.status(200);

        const html = pm.response.text();

        pm.expect(html).to.not.include("HTTP ERROR 500");

        const mensagemErroEsperada =
            "CPF ou e-mail já cadastrado no sistema.";

        pm.expect(html).to.include(mensagemErroEsperada);
    });

# Relatório de Execução de Testes --- API Cadastro de Pacientes

**Endpoint testado:** POST /pacientes

**Ambiente de testes:** Postman / Localhost

**Data de execução:** ***/***/\_\_\_\_

## Casos de Teste e Evidências

### CT01 --- CPF Duplicado

**Resultado esperado:**

Mensagem de erro informando CPF ou e-mail já cadastrado.

**Resultado obtido:**

200 OK

HTML contendo:

CPF ou e-mail já cadastrado no sistema.

**Status:** Aprovado

## Resumo dos Resultados

  -----------------------------------------------------------------------
  Total de Testes         Aprovados               Reprovados
  ----------------------- ----------------------- -----------------------
  1                       1                       0

  -----------------------------------------------------------------------