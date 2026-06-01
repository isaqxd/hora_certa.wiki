# Controle de Risco

**Projeto:** Hora Certa — Sistema de Gerenciamento de Saúde para Idosos
**Grupo:** G1 - Participante Geanne

---

## Introdução

Esta página descreve as ações de controle baseadas em testes para os modos de falha identificados na [Análise e Controle de Risco de Produto](https://github.com/isaqxd/hora_certa/wiki/An%C3%A1lise-e-Controle-de-Risco-de-Produto).

---

## Ações de Controle — Contribuição: Geanne Arruda

---

### TF-G01 — Cadastro sem contato de emergência

**Modo de falha controlado:** F-G01 — Sistema aceita cadastro sem contato de emergência

**Técnica:** Particionamento de Equivalência

**Descrição do teste:**
Enviar uma requisição POST para `/pacientes` com o campo `contatoEmergencia` vazio e verificar se o sistema rejeita o cadastro com mensagem de erro. O teste confirma se a validação de obrigatoriedade do contato de emergência está implementada no backend.

**Resultado esperado:** Sistema retorna mensagem de erro e não persiste o registro.

**Resultado obtido:** ❌ Sistema aceitou o cadastro — **defeito confirmado** (F-G01 não controlado).

**Evidência:** Teste executado no Postman — CT04 da API 1 na página de testes práticos de Geanne.

---

### TF-G02 — Cadastro com nome abaixo do mínimo

**Modo de falha controlado:** F-G02 — Sistema aceita nome com menos de 3 caracteres

**Técnica:** Análise de Valor Limite (BVA)

**Descrição do teste:**
Preencher o campo `nome` com 2 caracteres ("Ab") e submeter o formulário de cadastro de paciente. O teste verifica se o sistema aplica validação de tamanho mínimo no backend.

**Resultado esperado:** Sistema rejeita o cadastro e exibe mensagem de validação.

**Resultado obtido:** ❌ Sistema aceitou o cadastro — **defeito confirmado** (F-G02 não controlado).

**Evidência:** Teste executado com Robot Framework — CT01 do Teste de Interface 1 na página de testes práticos de Geanne.

---

### TF-G03 — Cadastro com CPF duplicado

**Modo de falha controlado:** F-G03 — Sistema aceita cadastro com CPF já existente

**Técnica:** Particionamento de Equivalência

**Descrição do teste:**
Enviar uma requisição POST para `/pacientes` com um CPF já cadastrado no sistema e verificar se o sistema rejeita o cadastro com mensagem de erro de CPF duplicado.

**Resultado esperado:** Sistema retorna mensagem "CPF ou e-mail já cadastrado no sistema." e não persiste o registro.

**Resultado obtido:** ✅ Sistema rejeitou o cadastro corretamente — **F-G03 controlado**.

**Evidência:** Teste executado no Postman — CT03 da API 1 na página de testes práticos de Geanne.

---

### TF-G04 — Acesso ao formulário de edição com ID inexistente

**Modo de falha controlado:** F-G04 — Sistema redireciona para formulário vazio quando ID não existe

**Técnica:** Particionamento de Equivalência

**Descrição do teste:**
Acessar o endpoint `GET /medicamentos/editar?id=999999` com um ID que não existe no banco de dados e verificar se o sistema exibe mensagem de erro adequada ao invés de redirecionar silenciosamente para o formulário de novo medicamento.

**Resultado esperado:** Sistema exibe mensagem informando que o medicamento não foi encontrado.

**Resultado obtido:** ❌ Sistema redirecionou para formulário de novo medicamento vazio sem notificar o usuário — **defeito confirmado** (F-G04 não controlado).

**Evidência:** Teste executado no Postman — CT04 da API 2 na página de testes práticos de Geanne.

---

### TF-G05 — Acesso ao formulário de edição com ID inválido

**Modo de falha controlado:** F-G05 — Sistema retorna HTTP 500 para ID vazio ou não numérico

**Técnica:** Particionamento de Equivalência

**Descrição do teste:**
Acessar os endpoints `GET /medicamentos/editar?id=` e `GET /medicamentos/editar?id=abc` e verificar se o sistema trata adequadamente a entrada inválida, retornando mensagem amigável ao invés de expor o stack trace da aplicação.

**Resultado esperado:** Sistema retorna mensagem de erro amigável sem expor detalhes técnicos internos.

**Resultado obtido:** ❌ Sistema retornou HTTP 500 com `NumberFormatException` e stack trace visível — **defeito confirmado** (F-G05 não controlado).

**Evidência:** Testes executados no Postman — CT02 e CT03 da API 2 na página de testes práticos de Geanne.
