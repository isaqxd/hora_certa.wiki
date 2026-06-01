# Monitoramento: Rastreabilidade

**Projeto:** Hora Certa — Sistema de Gerenciamento de Saúde para Idosos
**Grupo:** G1 - Participante Geanne

---

## Introdução

Esta página apresenta a Matriz de Rastreabilidade do sistema Hora Certa, relacionando os testes de aceite e testes de controle de falha com os requisitos funcionais (R#) e modos de falha (F#) identificados na análise FMEA.

---

## Índice de Requisitos

| ID  | Descrição                                    |
|-----|----------------------------------------------|
| R01 | Cadastrar paciente com dados válidos         |
| R02 | Rejeitar cadastro com CPF duplicado          |
| R03 | Rejeitar cadastro sem campos obrigatórios    |
| R04 | Carregar formulário de edição de medicamento |
| R05 | Salvar edição de medicamento                 |
| R06 | Listar pacientes cadastrados                 |
| R07 | Exibir botão de novo cadastro na lista       |
| R08 | Autenticar usuário com credenciais válidas   |
| R09 | Bloquear acesso sem sessão ativa             |
| R10 | Rejeitar login com credenciais inválidas     |

---

## Índice de Modos de Falha

| ID     | Descrição                                                        |
|--------|------------------------------------------------------------------|
| F-G01  | Sistema aceita cadastro sem contato de emergência                |
| F-G02  | Sistema aceita nome com menos de 3 caracteres                    |
| F-G03  | Sistema aceita cadastro com CPF já existente                     |
| F-G04  | Sistema redireciona para formulário vazio quando ID não existe   |
| F-G05  | Sistema retorna HTTP 500 para ID vazio ou não numérico           |

---

## Testes de Aceite — Contribuição: Geanne Arruda

| ID  | Descrição                                              |
|-----|--------------------------------------------------------|
| T-G01 | Cadastrar paciente com todos os campos válidos       |
| T-G02 | Rejeitar cadastro com nome vazio                     |
| T-G03 | Rejeitar cadastro com CPF duplicado                  |
| T-G04 | Carregar formulário de edição com ID válido          |
| T-G05 | Listar pacientes e verificar presença do botão de novo cadastro |

---

## Testes de Controle de Falha — Contribuição: Geanne Arruda

| ID     | Descrição                                                        |
|--------|------------------------------------------------------------------|
| TF-G01 | Verificar rejeição de cadastro sem contato de emergência         |
| TF-G02 | Verificar rejeição de nome com menos de 3 caracteres             |
| TF-G03 | Verificar rejeição de CPF duplicado                              |
| TF-G04 | Verificar comportamento ao acessar ID inexistente                |
| TF-G05 | Verificar tratamento de ID inválido no endpoint                  |

---

## Matriz de Rastreabilidade — Geanne Arruda

### Legenda

| Símbolo | Significado      |
|---------|-----------------|
| A       | Aprovado         |
| R       | Reprovado        |
| I       | Implementado     |
| C       | Em construção    |
| P       | Pendente         |
| —       | Não se aplica    |

---

### Testes de Aceite × Requisitos

| Teste  | Descrição                                    | R01 | R02 | R03 | R04 | R05 | R06 | R07 | R08 | R09 | R10 |
|--------|----------------------------------------------|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|
| T-G01  | Cadastrar paciente com todos os campos válidos | A   | —   | —   | —   | —   | —   | —   | —   | —   | —   |
| T-G02  | Rejeitar cadastro com nome vazio             | —   | —   | A   | —   | —   | —   | —   | —   | —   | —   |
| T-G03  | Rejeitar cadastro com CPF duplicado          | —   | A   | —   | —   | —   | —   | —   | —   | —   | —   |
| T-G04  | Carregar formulário de edição com ID válido  | —   | —   | —   | A   | —   | —   | —   | —   | —   | —   |
| T-G05  | Listar pacientes e verificar botão de novo cadastro | —   | —   | —   | —   | —   | A   | A   | —   | —   | —   |

---

### Testes de Controle de Falha × Modos de Falha

| Teste  | Descrição                                              | F-G01 | F-G02 | F-G03 | F-G04 | F-G05 |
|--------|--------------------------------------------------------|-------|-------|-------|-------|-------|
| TF-G01 | Verificar rejeição de cadastro sem contato de emergência | R     | —     | —     | —     | —     |
| TF-G02 | Verificar rejeição de nome com menos de 3 caracteres   | —     | R     | —     | —     | —     |
| TF-G03 | Verificar rejeição de CPF duplicado                    | —     | —     | A     | —     | —     |
| TF-G04 | Verificar comportamento ao acessar ID inexistente      | —     | —     | —     | R     | —     |
| TF-G05 | Verificar tratamento de ID inválido no endpoint        | —     | —     | —     | —     | R     |

---

## Resumo do Status

| Categoria              | Total | Aprovados | Reprovados |
|------------------------|-------|-----------|------------|
| Testes de Aceite       | 5     | 5         | 0          |
| Testes de Controle     | 5     | 1         | 4          |
| **Total**              | **10**| **6**     | **4**      |

**Observação:** Os 4 testes de controle reprovados confirmam os defeitos identificados durante a execução dos testes práticos. Esses defeitos estão documentados na página [Controle de Risco](https://github.com/isaqxd/hora_certa/wiki/Controle-de-Risco) e devem ser corrigidos antes de um eventual lançamento em produção.
