# Análise e Controle de Risco de Produto

**Projeto:** Hora Certa — Sistema de Gerenciamento de Saúde para Idosos
**Norma de referência:** FMEA de Produto
**Grupo:** G1

---

## Introdução

Esta página apresenta a Análise de Modos de Falha e Efeitos (FMEA) do sistema **Hora Certa**, focando nos modos de falha identificados nas funcionalidades de cadastro de pacientes e administração de medicamentos. A análise foi elaborada com base nos requisitos funcionais definidos na wiki e nos defeitos encontrados durante a execução dos testes práticos.

---

## Tabela FMEA

### Escala de Avaliação

**Severidade (S):** 1 (sem impacto) → 10 (impacto crítico ao usuário)

**Ocorrência (O):** 1 (muito improvável) → 10 (muito frequente)

**Detecção (D):** 1 (facilmente detectável) → 10 (muito difícil de detectar)

**RPN = S × O × D** — Valores acima de 60 indicam prioridade alta.

---

### Modos de Falha — Contribuição: Geanne Arruda

| ID  | Módulo              | Função                          | Modo de Falha                                              | Efeito                                                    | Causa Provável                                              | S  | O  | D  | RPN | Ação de Controle                                              |
|-----|---------------------|---------------------------------|------------------------------------------------------------|-----------------------------------------------------------|-------------------------------------------------------------|----|----|----|-----|---------------------------------------------------------------|
| F-G01 | Cadastro de Paciente | Validar campos obrigatórios     | Sistema aceita cadastro sem contato de emergência          | Paciente cadastrado sem informação de contato para emergências, comprometendo a segurança do idoso | Campo `contatoEmergencia` não possui validação de obrigatoriedade no backend | 9  | 4  | 3  | 108 | TF-G01 — Verificar se sistema rejeita cadastro com contato de emergência vazio |
| F-G02 | Cadastro de Paciente | Validar tamanho mínimo do nome  | Sistema aceita nome com menos de 3 caracteres              | Registro com nome inválido ou incompleto no banco de dados | Campo `nome` não possui validação de tamanho mínimo no backend | 6  | 4  | 3  | 72  | TF-G02 — Testar cadastro com nome de 1 e 2 caracteres         |
| F-G03 | Cadastro de Paciente | Validar unicidade do CPF        | Sistema aceita cadastro com CPF já existente               | Dois registros para o mesmo paciente, gerando duplicidade e risco de administração incorreta de medicamentos | Ausência de verificação de CPF duplicado antes de salvar   | 8  | 3  | 2  | 48  | TF-G03 — Tentar cadastrar dois pacientes com o mesmo CPF      |
| F-G04 | Editar Medicamento  | Carregar formulário por ID      | Sistema redireciona para formulário vazio quando ID não existe | Usuário vê formulário de novo medicamento sem aviso, podendo criar registro duplicado inadvertidamente | Endpoint `/medicamentos/editar` não trata ID inexistente, redirecionando silenciosamente | 7  | 3  | 4  | 84  | TF-G04 — Acessar edição com ID inexistente e verificar comportamento |
| F-G05 | Editar Medicamento  | Validar parâmetro ID            | Sistema retorna HTTP 500 para ID vazio ou não numérico     | Página de erro técnico exibida ao usuário, expondo stack trace da aplicação | Ausência de tratamento de exceção `NumberFormatException` no servlet | 7  | 3  | 2  | 42  | TF-G05 — Acessar `/medicamentos/editar?id=` e `/medicamentos/editar?id=abc` |

---

### Análise de Prioridade

| RPN       | Classificação | Modos de Falha          |
|-----------|---------------|-------------------------|
| ≥ 100     | 🔴 Crítico    | F-G01                   |
| 60 a 99   | 🟡 Alto       | F-G02, F-G04            |
| 30 a 59   | 🟢 Médio      | F-G03, F-G05            |

**F-G01 é o modo de falha mais crítico** (RPN = 108): o sistema aceita cadastro de paciente sem contato de emergência, o que representa risco direto à segurança do idoso em situações de emergência médica.

---

## Matriz FMEA — Severidade × Ocorrência

A matriz abaixo representa visualmente os modos de falha identificados, posicionados pela Severidade (eixo Y) e Ocorrência (eixo X).

```
Severidade
10 |         |         |         |         |
 9 |         |         |  F-G01  |         |
 8 |         |         |         |         |
 7 |         |         |  F-G04  |         |
 6 |         |         |  F-G02  |         |
 5 |         |         |         |         |
 4 |         |         |         |         |
 3 |         |         |         |         |
 2 |         |         |         |         |
 1 |         |         |         |         |
   +---------+---------+---------+---------+
             1-2       3-4       5-6       7-8   Ocorrência

⬛ F-G03: S=8, O=3
⬛ F-G05: S=7, O=3
```

### Zonas de risco

| Zona     | Cor   | Critério           |
|----------|-------|--------------------|
| Crítica  | 🔴    | S ≥ 8 e O ≥ 3     |
| Alta     | 🟡    | S ≥ 7 ou O ≥ 3    |
| Média    | 🟢    | S < 7 e O < 3     |

| Modo de Falha | S  | O  | Zona     |
|---------------|----|----|----------|
| F-G01         | 9  | 4  | 🔴 Crítica |
| F-G02         | 6  | 4  | 🟡 Alta   |
| F-G03         | 8  | 3  | 🔴 Crítica |
| F-G04         | 7  | 3  | 🟡 Alta   |
| F-G05         | 7  | 3  | 🟡 Alta   |

---

## Ações de Controle

As ações de controle baseadas em teste estão documentadas na página **[Controle de Risco](https://github.com/isaqxd/hora_certa/wiki/Controle-de-Risco)**.

| ID Ação | Modo de Falha Controlado | Descrição Resumida |
|---------|--------------------------|-------------------|
| TF-G01  | F-G01                    | Verificar rejeição de cadastro sem contato de emergência |
| TF-G02  | F-G02                    | Verificar rejeição de nome com menos de 3 caracteres |
| TF-G03  | F-G03                    | Verificar rejeição de CPF duplicado |
| TF-G04  | F-G04                    | Verificar comportamento ao acessar ID inexistente |
| TF-G05  | F-G05                    | Verificar tratamento de ID inválido no endpoint |
