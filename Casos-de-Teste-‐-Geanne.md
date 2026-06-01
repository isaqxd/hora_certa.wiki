# Casos de Teste — Geanne Arruda

**Projeto:** Hora Certa — Sistema de Gerenciamento de Saúde para Idosos

---

# Tabela de Decisão — POST /pacientes

---

## TC-G01 — Cadastrar paciente com todos os campos válidos

**Técnica:** Tabela de Decisão
**Referência:** R01 — Cadastrar paciente com dados válidos

**Pré-condições:**
- Usuário autenticado no sistema
- Sistema rodando em `localhost:8080`

**Dados de Entrada:**
```
nome=Maria Silva
email=maria2@saude.com
cpf=55566677788
tipo=PACIENTE
contatoEmergencia=João Silva - (71) 99999-0000
status=ATIVO
senha=Teste@123
confirmacao=Teste@123
```

**Passos:**
1. Autenticar no sistema via POST `/login`
2. Enviar requisição POST para `/pacientes` com os dados acima
3. Verificar a resposta retornada

**Resultado Esperado:**
Sistema retorna 200 OK com mensagem "Cadastro salvo com sucesso!" e paciente aparece na lista.

**Resultado Obtido:**
200 OK — "Cadastro salvo com sucesso!" — paciente apareceu na lista de pacientes.

**Status:** ✅ Aprovado

---

## TC-G02 — Rejeitar cadastro com nome vazio

**Técnica:** Tabela de Decisão
**Referência:** R03 — Rejeitar cadastro sem campos obrigatórios

**Pré-condições:**
- Usuário autenticado no sistema

**Dados de Entrada:**
```
nome=
email=sem_nome2@saude.com
cpf=66677788899
tipo=PACIENTE
contatoEmergencia=João Silva - (71) 99999-0000
status=ATIVO
senha=Teste@123
confirmacao=Teste@123
```

**Passos:**
1. Autenticar no sistema via POST `/login`
2. Enviar requisição POST para `/pacientes` com nome vazio
3. Verificar a resposta retornada

**Resultado Esperado:**
Sistema rejeita o cadastro e exibe mensagem "O nome é obrigatório."

**Resultado Obtido:**
200 OK — "O nome é obrigatório." — cadastro não realizado.

**Status:** ✅ Aprovado

---

## TC-G03 — Rejeitar cadastro com CPF duplicado

**Técnica:** Tabela de Decisão
**Referência:** R02 — Rejeitar cadastro com CPF duplicado

**Pré-condições:**
- Usuário autenticado no sistema
- CPF `00000000000` já cadastrado no banco

**Dados de Entrada:**
```
nome=Ana Souza
email=ana2@saude.com
cpf=00000000000
tipo=PACIENTE
contatoEmergencia=João Silva - (71) 99999-0000
status=ATIVO
senha=Teste@123
confirmacao=Teste@123
```

**Passos:**
1. Autenticar no sistema via POST `/login`
2. Enviar requisição POST para `/pacientes` com CPF já existente
3. Verificar a resposta retornada

**Resultado Esperado:**
Sistema rejeita o cadastro e exibe mensagem "CPF ou e-mail já cadastrado no sistema."

**Resultado Obtido:**
200 OK — "CPF ou e-mail já cadastrado no sistema." — cadastro não realizado.

**Status:** ✅ Aprovado

---

## TC-G04 — Rejeitar cadastro sem contato de emergência

**Técnica:** Tabela de Decisão
**Referência:** F-G01 — Sistema aceita cadastro sem contato de emergência

**Pré-condições:**
- Usuário autenticado no sistema

**Dados de Entrada:**
```
nome=Carlos Lima
email=carlos2@saude.com
cpf=77788899900
tipo=PACIENTE
contatoEmergencia=
status=ATIVO
senha=Teste@123
confirmacao=Teste@123
```

**Passos:**
1. Autenticar no sistema via POST `/login`
2. Enviar requisição POST para `/pacientes` com contato de emergência vazio
3. Verificar a resposta retornada

**Resultado Esperado:**
Sistema rejeita o cadastro com mensagem de campo obrigatório.

**Resultado Obtido:**
200 OK — "Cadastro salvo com sucesso!" — sistema aceitou o cadastro sem contato de emergência.

**Status:** ❌ Reprovado — **Defeito F-G01 confirmado.**

---

# Particionamento de Equivalência — GET /medicamentos/editar

---

## TC-G05 — Carregar formulário com ID válido

**Técnica:** Particionamento de Equivalência
**Referência:** R04 — Carregar formulário de edição de medicamento

**Pré-condições:**
- Usuário autenticado no sistema
- Medicamento com ID=1 cadastrado no banco

**Dados de Entrada:**
```
GET /medicamentos/editar?id=1
```

**Passos:**
1. Autenticar no sistema via POST `/login`
2. Enviar requisição GET para `/medicamentos/editar?id=1`
3. Verificar a resposta retornada

**Resultado Esperado:**
200 OK — formulário de edição carregado com os dados do medicamento.

**Resultado Obtido:**
200 OK — formulário "Editar Medicamento" carregado com dados do medicamento "Losartana 50mg EDITA".

**Status:** ✅ Aprovado

---

## TC-G06 — Retornar erro para ID vazio

**Técnica:** Particionamento de Equivalência
**Referência:** F-G05 — Sistema retorna HTTP 500 para ID vazio

**Pré-condições:**
- Usuário autenticado no sistema

**Dados de Entrada:**
```
GET /medicamentos/editar?id=
```

**Passos:**
1. Autenticar no sistema via POST `/login`
2. Enviar requisição GET para `/medicamentos/editar?id=` (valor vazio)
3. Verificar a resposta retornada

**Resultado Esperado:**
Sistema retorna mensagem amigável sem expor detalhes técnicos.

**Resultado Obtido:**
500 Server Error — `NumberFormatException: For input string: ""` — stack trace exposto.

**Status:** ❌ Reprovado — **Defeito F-G05 confirmado.**

---

## TC-G07 — Retornar erro para ID não numérico

**Técnica:** Particionamento de Equivalência
**Referência:** F-G05 — Sistema retorna HTTP 500 para ID não numérico

**Pré-condições:**
- Usuário autenticado no sistema

**Dados de Entrada:**
```
GET /medicamentos/editar?id=abc
```

**Passos:**
1. Autenticar no sistema via POST `/login`
2. Enviar requisição GET para `/medicamentos/editar?id=abc`
3. Verificar a resposta retornada

**Resultado Esperado:**
Sistema retorna mensagem amigável sem expor detalhes técnicos.

**Resultado Obtido:**
500 Server Error — `NumberFormatException: For input string: "abc"` — stack trace exposto.

**Status:** ❌ Reprovado — **Defeito F-G05 confirmado.**

---

## TC-G08 — Tratar ID inexistente adequadamente

**Técnica:** Particionamento de Equivalência
**Referência:** F-G04 — Sistema redireciona para formulário vazio quando ID não existe

**Pré-condições:**
- Usuário autenticado no sistema
- ID 999999 não cadastrado no banco

**Dados de Entrada:**
```
GET /medicamentos/editar?id=999999
```

**Passos:**
1. Autenticar no sistema via POST `/login`
2. Enviar requisição GET para `/medicamentos/editar?id=999999`
3. Verificar a resposta retornada

**Resultado Esperado:**
Sistema informa que o medicamento não foi encontrado.

**Resultado Obtido:**
200 OK — sistema redirecionou silenciosamente para formulário de novo medicamento vazio, sem notificar o usuário.

**Status:** ❌ Reprovado — **Defeito F-G04 confirmado.**

---

# Análise de Valor Limite — Campo Nome

---

## TC-G09 — Rejeitar nome com 2 caracteres (abaixo do mínimo)

**Técnica:** Análise de Valor Limite (BVA)
**Referência:** F-G02 — Sistema aceita nome com menos de 3 caracteres

**Pré-condições:**
- Usuário autenticado no sistema
- Sistema rodando em `localhost:8080`

**Dados de Entrada:**
```
nome=Ab (2 caracteres — abaixo do mínimo)
email=ct01geanne@saude.com
cpf=44433322211
contatoEmergenciaTel=99111-0001
senha=Teste@123
confirmacao=Teste@123
```

**Passos:**
1. Autenticar no sistema
2. Acessar `/pacientes/novo`
3. Preencher campo nome com "Ab" (2 caracteres)
4. Preencher demais campos obrigatórios
5. Clicar em Salvar
6. Verificar comportamento do sistema

**Resultado Esperado:**
Sistema rejeita o cadastro com mensagem de validação de tamanho mínimo.

**Resultado Obtido:**
Sistema aceitou o cadastro e redirecionou para a lista de pacientes — campo nome sem validação de tamanho mínimo no backend.

**Status:** ❌ Reprovado — **Defeito F-G02 confirmado.**

---

## TC-G10 — Aceitar nome com 3 caracteres (no mínimo)

**Técnica:** Análise de Valor Limite (BVA)
**Referência:** R01 — Cadastrar paciente com dados válidos

**Pré-condições:**
- Usuário autenticado no sistema

**Dados de Entrada:**
```
nome=Bia (3 caracteres — exatamente no mínimo)
email=ct02geanne@saude.com
cpf=55544433322
contatoEmergenciaTel=99111-0002
senha=Teste@123
confirmacao=Teste@123
```

**Passos:**
1. Autenticar no sistema
2. Acessar `/pacientes/novo`
3. Preencher campo nome com "Bia" (3 caracteres)
4. Preencher demais campos obrigatórios
5. Clicar em Salvar
6. Verificar comportamento do sistema

**Resultado Esperado:**
Sistema aceita o cadastro e redireciona para a lista de pacientes.

**Resultado Obtido:**
Sistema aceitou o cadastro e redirecionou para a lista de pacientes.

**Status:** ✅ Aprovado

---

# Particionamento de Equivalência — Lista de Pacientes (Interface)

---

## TC-G11 — Lista de pacientes deve carregar corretamente

**Técnica:** Particionamento de Equivalência
**Referência:** R06 — Listar pacientes cadastrados

**Pré-condições:**
- Usuário autenticado no sistema
- Pelo menos um paciente cadastrado

**Dados de Entrada:**
```
URL: /pacientes/lista
Usuário: admin@saude.com
```

**Passos:**
1. Autenticar no sistema
2. Acessar `/pacientes/lista`
3. Verificar se a tabela de pacientes é exibida
4. Verificar se as colunas Nome, CPF e E-mail estão presentes

**Resultado Esperado:**
Tela carrega com tabela contendo colunas Nome, CPF e E-mail.

**Resultado Obtido:**
Tela carregou corretamente com a tabela e todas as colunas esperadas.

**Status:** ✅ Aprovado

---

## TC-G12 — Botão de novo cadastro deve estar visível

**Técnica:** Particionamento de Equivalência
**Referência:** R07 — Exibir botão de novo cadastro na lista

**Pré-condições:**
- Usuário autenticado no sistema

**Dados de Entrada:**
```
URL: /pacientes/lista
Usuário: admin@saude.com
```

**Passos:**
1. Autenticar no sistema
2. Acessar `/pacientes/lista`
3. Verificar se o elemento de link para `/pacientes/novo` está presente na tela

**Resultado Esperado:**
Botão "Novo Cadastro" visível e acessível na tela.

**Resultado Obtido:**
Botão "Novo Cadastro" presente e acessível.

**Status:** ✅ Aprovado
