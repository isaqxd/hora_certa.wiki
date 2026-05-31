Esta coleção contém testes automatizados para a aplicação web **hora_certa**, com foco em validar dois comportamentos
centrais do backend utilizando o **Particionamento de Equivalência** como estratégia de teste.

### /dashboard — Filtro de Autenticação (AuthFilter)

Testa a proteção do `AuthFilter` na rota `/dashboard`, cobrindo duas partições de equivalência:

- **Cenário A – Sessão Nula (Acesso Negado):** Envia uma requisição `GET` sem cookies. Espera um redirecionamento `302`
  para `/login`, confirmando que usuários não autenticados são bloqueados.

- **Cenário B – Sessão Válida (Acesso Permitido):** Envia uma requisição `GET` com um cookie `JSESSIONID` válido. Espera
  uma resposta `200 OK` contendo o HTML do Dashboard, confirmando que usuários autenticados têm acesso liberado.

### /pacientes — Regra de Unicidade do CPF (RdN01)

Testa a regra de negócio que impede o cadastro de CPFs duplicados via `POST /pacientes`:

- **pacientes:** Envia uma requisição completa e bem formada com um CPF já cadastrado. Espera uma resposta `200 OK`(
  redirecionamento de volta ao formulário) sem `HTTP ERROR 500`, e valida que a mensagem de erro do `UsuarioService` é
  renderizada na resposta HTML.

***

## /dashboard

**Objetivo:** Provar que o `AuthFilter` protege a rota. Uma partição testa o acesso sem estar logado (rejeitado), e a
outra testa com a sessão ativa (permitido).

### GET Cenário A: Sessão Nula (Acesso Negado)

```
GET | {{baseurl}}/dashboard
```

### Cenário A: Sessão Nula (Acesso Negado)

- **Método:** `GET`
- **URL:** `http://localhost:8080/dashboard`
- **Headers / Body:** Vazios (sem cookies).
- **Aba "Tests" (Código do Teste):**

```javascript
pm.test("API 1 (Sessão Nula) - Deve barrar usuário anônimo com 302", function () {
    pm.response.to.have.status(302);
    const localRedirecionamento = pm.response.headers.get("Location");
    pm.expect(localRedirecionamento).to.include("/login");
})
 ```

### Cenário B: Sessão Válida (Acesso Permitido)

```
GET | {{baseurl}}/dashboard
```

- **Método:** `GET`
- **URL:** `http://localhost:8080/dashboard`
- **Aba "Tests" (Código do Teste):**

JavaScript

```javascript
pm.test("API 1 (Sessão Ativa) - Deve permitir acesso com 200 OK", function () {
    // Garante que o painel de resultados vai aparecer
    pm.response.to.have.status(200);
    // Confirma que o HTML é o do dashboard.jsp
    pm.expect(pm.response.text()).to.include("Dashboard");
});
 ```

***

## /pacientes

### API 2: POST `/pacientes` (Unicidade do CPF — Particionamento de Equivalência / RdN01)

**Objetivo:** Validar a regra de negócio que impede CPFs duplicados. A partição de teste envia dados completos
aceitáveis pelo seu UsuarioService.fromParams para evitar erros internos (como o erro 500), mas usando um CPF repetido.

```
POST | {{baseurl}}/pacientes
```

- **Método:** `POST`
- **URL:** `http://localhost:8080/pacientes`
- **Body:** selecione **x-www-form-urlencoded** e preencha a tabela exatamente com estas chaves (para alimentar
  perfeitamente o seu método do Java):
- **Aba "Tests" (Código do Teste):**

``` javascript
pm.test("API 2 (RdN01) - Deve tratar requisição e validar CPF duplicado no HTML", function () {
    // O servlet intercepta o CPF igual, impede o cadastro e faz o forward (200 OK) voltando para a página
    pm.response.to.have.status(200);
    const html = pm.response.text();
    // Teste de segurança: garante que nenhum parâmetro foi nulo e o erro 500 sumiu
    pm.expect(html).to.not.include("HTTP ERROR 500");
    // Valida se o HTML renderizou o texto guardado na variável ${erro} do seu UsuarioService
    const mensagemErroEsperada = "CPF ou e-mail já cadastrado no sistema.";
    pm.expect(html).to.include(mensagemErroEsperada);
});
 ```
### Query Params:
| key   | value                   |
|-------|-------------------------|
| nome  | Paciente Teste Repetido |
| email | teste@saude.com         |
| cpf   | 000.000.000-00          |
| tipo  | PACIENTE                |
