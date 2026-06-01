# Testes de API — Gabriel Saraiva

---

# Teste de API 1 — POST /trocar-senha

## Modelagem de Teste de API — Tabela de Decisão

### Endpoint

`POST /trocar-senha`

### Tabela de Decisão — Validação de Senha Atual e Força da Nova Senha

Considerando que o usuário **não** está no seu primeiro login, o sistema exige a senha atual e uma nova senha que atenda aos requisitos mínimos (mínimo de 8 caracteres, letras, números e símbolo). A confirmação da senha foi mantida igual à nova senha em todos os casos para isolar as condições testadas.

| Condição / Regra | CT01 | CT02 | CT03 | CT04 |
|------------------|------|------|------|------|
| R1 — `senhaAtual` é válida (confere com o banco)? | S | S | N | N |
| R2 — `novaSenha` atende aos requisitos mínimos? | S | N | S | N |
| **Resultado esperado** | Redirecionamento para /dashboard | Erro: "A senha deve ter ao menos 8 caracteres..." | Erro: "Senha atual incorreta." | Erros de validação (Senha incorreta e/ou Requisitos) |

### Casos de Teste Derivados

**CT01 — Validação de Sucesso (Senhas corretas e fortes)**

| Campo | Valor |
|-------|-------|
| senhaAtual | SenhaAntiga@123 |
| novaSenha | SenhaNova@2025 |
| confirmacao | SenhaNova@2025 |

Resultado esperado: Status 302 — Redirecionamento para `/dashboard?msg=senha_atualizada`

**CT02 — Senha atual válida, mas nova senha fraca**

| Campo | Valor |
|-------|-------|
| senhaAtual | SenhaAntiga@123 |
| novaSenha | fraca123 |
| confirmacao | fraca123 |

Resultado esperado: Status 200 — Mensagem no HTML: `A senha deve ter ao menos 8 caracteres com letras, números e um caractere especial.`

**CT03 — Senha atual inválida, mas nova senha forte**

| Campo | Valor |
|-------|-------|
| senhaAtual | SenhaErrada@000 |
| novaSenha | SenhaNova@2025 |
| confirmacao | SenhaNova@2025 |

Resultado esperado: Status 200 — Mensagem no HTML: `Senha atual incorreta.`

**CT04 — Senha atual inválida e nova senha fraca**

| Campo | Valor |
|-------|-------|
| senhaAtual | SenhaErrada@000 |
| novaSenha | fraca123 |
| confirmacao | fraca123 |

Resultado esperado: Status 200 — Mensagem no HTML indicando erro na senha atual ou na força da senha (dependendo da ordem de validação do backend).

---

## Documentação da API — Troca de Senha

### Endpoint

`POST /trocar-senha`

### Descrição

Responsável por atualizar a senha do usuário autenticado. Processado pelo `TrocarSenhaServlet`. O sistema valida se a senha atual confere e se a nova senha atende à política de segurança estabelecida (letras, números, especial e min. 8 caracteres).

### Requisição

**Headers**

| Key | Value |
|-----|-------|
| Content-Type | application/x-www-form-urlencoded |

**Body**

| Key | Value |
|-----|-------|
| senhaAtual | SenhaAntiga@123 |
| novaSenha | SenhaNova@2025 |
| confirmacao | SenhaNova@2025 |

### Respostas

**302 — Senha alterada com sucesso:**

```

Resposta https = 302
Location = http://localhost:8080/dashboard?msg=senha_atualizada
Redireciona para o JSP do dashboard

```

**200 — Nova Senha fraca:**

```

Resposta https = 200
Location = (Vazio / Sem redirecionamento)
Redireciona para o JSP da tela de trocar senha com erro "A senha deve ter ao menos 8 caracteres com letras, números e um caractere especial."

```

**200 — Senha atual incorreta:**

```

Resposta https = 200
Location = (Vazio / Sem redirecionamento)
Redireciona para o JSP da tela de trocar senha com erro "Senha atual incorreta."

```

---

## Implementação no Postman

`POST http://localhost:8080/trocar-senha`

### Configuração padrão da requisição

**Headers**

| Key | Value |
|-----|-------|
| Content-Type | application/x-www-form-urlencoded |

**Autenticação**

Necessário autenticar com um cookie de uma sessão válida. Execute `POST /login` antes dos testes. Nas Settings da requisição, desative **Automatically follow redirects** para capturar o status 302.

### Caso de Teste 01 — Senha alterada com sucesso

**Body (Request)**

| Key | Value |
|-----|-------|
| senhaAtual | SenhaAntiga@123 |
| novaSenha | SenhaNova@2025 |
| confirmacao | SenhaNova@2025 |

**Testes (Postman - Scripts > Post-response)**

```javascript
pm.test("Status code deve ser 302", function () {
    pm.response.to.have.status(302);
});
pm.test("Validar redirecionamento para a página correta", function () {
    pm.response.to.have.header("Location");
    var locationHeader = pm.response.headers.get("Location");
    pm.expect(locationHeader).to.include("/dashboard");
});

```

### Caso de Teste 02 — Senha atual válida, nova senha fraca

**Body (Request)**

| Key | Value |
| --- | --- |
| senhaAtual | SenhaAntiga@123 |
| novaSenha | fraca123 |
| confirmacao | fraca123 |

**Testes (Postman - Scripts > Post-response)**

```javascript
pm.test("Status code deve ser 200", function () {
    pm.response.to.have.status(200);
});
pm.test("Validar mensagem de senha fraca no HTML", function () {
    var htmlTexto = pm.response.text();
    pm.expect(htmlTexto).to.include("A senha deve ter ao menos 8 caracteres");
});

```

### Caso de Teste 03 — Senha atual incorreta, nova senha forte

**Body (Request)**

| Key | Value |
| --- | --- |
| senhaAtual | SenhaErrada@000 |
| novaSenha | SenhaNova@2025 |
| confirmacao | SenhaNova@2025 |

**Testes (Postman - Scripts > Post-response)**

```javascript
pm.test("Status code deve ser 200", function () {
    pm.response.to.have.status(200);
});
pm.test("Validar mensagem de senha atual incorreta no HTML", function () {
    var htmlTexto = pm.response.text();
    pm.expect(htmlTexto).to.include("Senha atual incorreta");
});

```

---

## Relatório de Execução de Testes — API de Troca de Senha

### Endpoint testado

`POST /trocar-senha`

### Ambiente de testes

| Item | Valor |
| --- | --- |
| Ferramenta | Postman |
| Ambiente | Local (localhost) |
| Base URL | http://localhost:8080 |
| Data de execução | 30/05/2026 |

### Casos de Teste e Evidências

**CT01 — Sucesso**

Resultado esperado: 302 — Redirecionamento para /dashboard

Resultado obtido: 302 — Redirecionamento para /dashboard

Status: **Aprovado**

Evidência (Response Headers - Postman):

```
HTTP/1.1 302 Found
Location: http://localhost:8080/dashboard?msg=senha_atualizada

```

**CT02 — Nova senha fraca**

Resultado esperado: 200 — "A senha deve ter ao menos 8 caracteres..."

Resultado obtido: 200 — "A senha deve ter ao menos 8 caracteres..."

Status: **Aprovado**

Evidência (Response Body HTML - Postman):

```html
<div class="alert alert-danger">
  <i class="fa-solid fa-circle-xmark"></i> A senha deve ter ao menos 8 caracteres com letras, números e um caractere especial.
</div>

```

**CT03 — Senha atual incorreta**

Resultado esperado: 200 — mensagem "Senha atual incorreta."

Resultado obtido: 200 — "Senha atual incorreta."

Status: **Aprovado**

Evidência (Response Body HTML - Postman):

```html
<div class="alert alert-danger">
  <i class="fa-solid fa-circle-xmark"></i> Senha atual incorreta.
</div>

```

### Resumo dos resultados

| Total de testes | Aprovados | Reprovados |
| --- | --- | --- |
| 3 | 3 | 0 |

### Conclusão

Os testes da API utilizando a Tabela de Decisão confirmaram que o sistema aplica rigorosamente o cruzamento das regras de negócio estipuladas. A atualização de senha só ocorre se ambas as condições (senha atual legítima e nova senha dentro dos parâmetros de segurança) forem satisfeitas.

---
