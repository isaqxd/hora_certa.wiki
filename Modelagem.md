# Modelagem
 
**Projeto:** Hora Certa — Sistema de Gerenciamento de Saúde para Idosos
**Grupo:** G1
 
---
 
## Introdução
 
Esta página centraliza os casos de teste modelados para o sistema Hora Certa, organizados por técnica de teste de caixa preta. Todos os casos seguem o template definido na página [Modelo de Caso de Teste](https://github.com/isaqxd/hora_certa/wiki/Modelo-de-Caso-de-Teste).
 
---
 
## Contribuição: Geanne Arruda
 
### Técnica: Tabela de Decisão (TD)
 
Aplicada no endpoint **POST /pacientes** para testar combinações de campos obrigatórios no cadastro de pacientes.
 
| ID | Nome | Referência | Status |
|----|------|------------|--------|
| TC-G01 | Cadastrar paciente com todos os campos válidos | R01 | ✅ Aprovado |
| TC-G02 | Rejeitar cadastro com nome vazio | R03 | ✅ Aprovado |
| TC-G03 | Rejeitar cadastro com CPF duplicado | R02 | ✅ Aprovado |
| TC-G04 | Rejeitar cadastro sem contato de emergência | F-G01 | ❌ Reprovado |
 
---
 
### Técnica: Particionamento de Equivalência (PE)
 
Aplicada no endpoint **GET /medicamentos/editar** para testar classes de valores do parâmetro `id`.
 
| ID | Nome | Referência | Status |
|----|------|------------|--------|
| TC-G05 | Carregar formulário com ID válido | R04 | ✅ Aprovado |
| TC-G06 | Retornar erro para ID vazio | F-G05 | ❌ Reprovado |
| TC-G07 | Retornar erro para ID não numérico | F-G05 | ❌ Reprovado |
| TC-G08 | Tratar ID inexistente adequadamente | F-G04 | ❌ Reprovado |
 
---
 
### Técnica: Análise de Valor Limite (BVA)
 
Aplicada no campo **nome** do formulário de cadastro de paciente para testar os limites mínimo e máximo.
 
| ID | Nome | Referência | Status |
|----|------|------------|--------|
| TC-G09 | Rejeitar nome com 2 caracteres (abaixo do mínimo) | F-G02 | ❌ Reprovado |
| TC-G10 | Aceitar nome com 3 caracteres (no mínimo) | R01 | ✅ Aprovado |
 
---
 
### Técnica: Particionamento de Equivalência (PE) — Interface
 
Aplicada na **tela de lista de pacientes** para verificar o carregamento correto da interface.
 
| ID | Nome | Referência | Status |
|----|------|------------|--------|
| TC-G11 | Lista de pacientes deve carregar corretamente | R06 | ✅ Aprovado |
| TC-G12 | Botão de novo cadastro deve estar visível | R07 | ✅ Aprovado |
 
---
 
## Resumo por Técnica
 
| Técnica | Total de CTs | Aprovados | Reprovados |
|---------|-------------|-----------|------------|
| Tabela de Decisão | 4 | 3 | 1 |
| Particionamento de Equivalência (API) | 4 | 1 | 3 |
| Análise de Valor Limite | 2 | 1 | 1 |
| Particionamento de Equivalência (Interface) | 2 | 2 | 0 |
| **Total** | **12** | **7** | **5** |
 