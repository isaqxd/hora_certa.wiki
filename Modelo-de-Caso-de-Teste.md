# Modelo de Caso de Teste

**Projeto:** Hora Certa — Sistema de Gerenciamento de Saúde para Idosos
**Grupo:** G1

---

## Introdução

Esta página define o template padrão para documentação de casos de teste do projeto Hora Certa. Todos os casos de teste devem seguir este modelo para garantir padronização e rastreabilidade.

---

## Template

```
ID do Caso de Teste: [TC-XXX]
Nome: [Nome descritivo do caso de teste]
Técnica: [Particionamento de Equivalência / Análise de Valor Limite / Tabela de Decisão]
Referência: [Requisito funcional ou Modo de Falha relacionado]

Pré-condições:
- [Liste as condições necessárias antes da execução]

Dados de Entrada:
- [Liste os dados utilizados no teste]

Passos:
1. [Passo 1]
2. [Passo 2]
3. [Passo 3]

Resultado Esperado:
- [Descreva o comportamento esperado do sistema]

Resultado Obtido:
- [Descreva o comportamento real observado]

Status: [Aprovado / Reprovado]

Observações:
- [Informações adicionais relevantes]
```

---

## Instruções de Preenchimento

| Campo | Instrução |
|-------|-----------|
| **ID** | Identificador único no formato TC-G01, TC-G02... (G = inicial do integrante) |
| **Nome** | Descrição clara e objetiva do que está sendo testado |
| **Técnica** | Técnica de caixa preta utilizada na modelagem |
| **Referência** | Código do requisito (R01, R02...) ou modo de falha (F-G01...) |
| **Pré-condições** | Estado do sistema antes do teste (ex: usuário autenticado) |
| **Dados de Entrada** | Valores exatos utilizados na execução |
| **Passos** | Sequência de ações realizadas |
| **Resultado Esperado** | Comportamento correto do sistema conforme especificação |
| **Resultado Obtido** | Comportamento real observado durante a execução |
| **Status** | Aprovado se resultado obtido = esperado; Reprovado caso contrário |

---

## Estados Possíveis

| Status | Descrição |
|--------|-----------|
| ✅ Aprovado | Resultado obtido igual ao esperado |
| ❌ Reprovado | Resultado obtido diferente do esperado |
| ⏳ Pendente | Teste ainda não executado |
| 🔄 Em construção | Teste em processo de elaboração |
