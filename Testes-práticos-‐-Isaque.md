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
