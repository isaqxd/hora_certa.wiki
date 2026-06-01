# **Integrante 5 - Lídian**

# **API 1 - Ativar Conta (Particionamento de Equivalência)**

## **Endpoint**

GET /pacientes/ativar?id=X

## **Particionamento de Equivalência**

| **Classe**                 | **Tipo** |
| -------------------------- | -------- |
| ID válido cadastrado       | Válida   |
| ---                        | ---      |
| ID inválido ou inexistente | Inválida |
| ---                        | ---      |

**Casos de Teste e Evidências**

### **CT01 - ID válido**

**Requisição executada:**

GET <http://localhost:8080/pacientes/ativar?id=1>

**Resultado esperado:**

- Paciente ativado com sucesso.
- Redirecionamento para a listagem de pacientes.

**Resultado obtido:**

- Status HTTP 200 OK.
- Retorno da tela de login do sistema.
- Não ocorreu o redirecionamento esperado para a listagem de pacientes.

**Status:**

Falhou

**Evidência (Response Body - Postman):**

- &lt;title&gt;Login - Sistema de Medicamentos&lt;/title&gt;

### **CT02 - ID inválido**

**Requisição executada:**

GET <http://localhost:8080/pacientes/ativar?id=-999>

**Resultado esperado:**

- Exibição de mensagem informando que o paciente não foi encontrado.
- Nenhuma alteração nos dados do sistema.

**Resultado obtido:**

- Status HTTP 200 OK.
- Retorno da tela de login do sistema.
- O sistema apresentou o mesmo comportamento para ID válido e inválido.

**Status:**

Falhou

**Evidência (Response Body - Postman):**

- &lt;title&gt;Login - Sistema de Medicamentos&lt;/title&gt;

### **Conclusão da Execução**

Durante a execução dos testes do endpoint /pacientes/ativar, observou-se que tanto para um ID válido quanto para um ID inválido o sistema retornou Status HTTP 200 OK e exibiu a tela de login. Dessa forma, não foi possível validar o comportamento esperado da funcionalidade de ativação de pacientes. O resultado indica que a execução da funcionalidade pode estar condicionada à autenticação da sessão do usuário.

### **Evidência - CT01 — ID válido**
<img width="766" height="759" alt="image" src="https://github.com/user-attachments/assets/601fe634-697d-4df8-b1ae-0810025b8ce0" />

### **Evidência - CT02 — ID inválido**
<img width="660" height="685" alt="image" src="https://github.com/user-attachments/assets/6df16849-c61e-4351-a0de-9d6a77677cae" />

## **Ativar Paciente**

### **Endpoint**

GET /pacientes/ativar?id=X

### **Descrição**

Responsável por ativar um paciente previamente cadastrado no sistema.

### **Requisição**

#### **Query String**

| **Parâmetro** | **Valor** |
| ------------- | --------- |
| id            | 2         |
| ---           | ---       |

## **Implementação no Postman**

### **Requisição**

GET [http://localhost:8080/pacientes/ativar?id=](http://localhost:8080/pacientes/ativar?id=1)2

### **Testes (Postman)**

pm.test("Status code deve ser 200", function () {

pm.response.to.have.status(200);

});

pm.test("Validar retorno da tela de login", function () {

var htmlTexto = pm.response.text();

pm.expect(htmlTexto).to.include("Login - Sistema de Medicamentos");

});

## **Relatório de Execução de Testes - API Ativar Paciente**

### **Endpoint testado**

GET /pacientes/ativar?id=2

### **Ambiente de testes**

Ferramenta: Postman

Ambiente: Localhost

Base URL: [http://localhost:8080](http://localhost:8080/)

### **Resultado Esperado**

- Paciente ativado.
- Redirecionamento para a lista de pacientes.

### **Resultado Obtido**

- Status HTTP 200 OK.
- Retorno da tela de login do sistema.

### **Status**

Falhou

### **Evidência**

Resposta HTML contendo:

### **Evidências **
<img width="1044" height="1080" alt="image" src="https://github.com/user-attachments/assets/7beb220a-35eb-43ae-aff2-e7af2893267d" />

# **API 2 - Excluir Medicamento (Particionamento de Equivalência)**

## **Endpoint**

GET /medicamentos/excluir?id=X

## **Particionamento de Equivalência**

| **Classe**                 | **Tipo** |
| -------------------------- | -------- |
| ID válido cadastrado       | Válida   |
| ---                        | ---      |
| ID inválido ou inexistente | Inválida |
| ---                        | ---      |

## **Casos de Teste e Evidências**

### **CT01 - ID válido**

**Requisição executada:**

GET <http://localhost:8080/medicamentos/excluir?id=1>

**Resultado esperado:**

- Medicamento excluído com sucesso.
- Redirecionamento para /medicamentos/lista?msg=excluido.

**Resultado obtido:**

- Status HTTP 200 OK.
- Retorno da tela de login do sistema.
- Não ocorreu o redirecionamento esperado para a listagem de medicamentos.

**Status:**

Falhou

**Evidência (Response Body - Postman):**

&lt;title&gt;Login - Sistema de Medicamentos&lt;/title&gt;

### **CT02 - ID inválido**

**Requisição executada:**

GET <http://localhost:8080/medicamentos/excluir?id=-999>

**Resultado esperado:**

- Exibição de mensagem informando que o medicamento não foi encontrado.
- Nenhuma exclusão realizada.

**Resultado obtido:**

- Status HTTP 200 OK.
- Retorno da tela de login do sistema.
- O sistema apresentou o mesmo comportamento para ID válido e inválido.

**Status:**

Falhou

**Evidência (Response Body - Postman):**

&lt;title&gt;Login - Sistema de Medicamentos&lt;/title&gt;

### **Conclusão da Execução**

Durante a execução dos testes do endpoint /medicamentos/excluir, observou-se que tanto para um ID válido quanto para um ID inválido o sistema retornou Status HTTP 200 OK e exibiu a tela de login. Dessa forma, não foi possível validar o comportamento esperado da funcionalidade de exclusão de medicamentos. O resultado indica que a execução da funcionalidade pode estar condicionada à autenticação da sessão do usuário.

### **Evidências - CT01 — ID válido**
<img width="764" height="741" alt="image" src="https://github.com/user-attachments/assets/58f5e90e-bbf9-417c-91b0-70db8caf0af5" />

### **Evidências - CT02 — ID inválido**
<img width="723" height="748" alt="image" src="https://github.com/user-attachments/assets/5f894907-cb6f-4367-943c-f84274bdd2a3" />


# **UI 1 - Lista de Pacientes (Tabela de Decisão)**

## **Tela**

/pacientes/lista.jsp

## **Tabela de Decisão**

| **Condição / Regra**           | **CT01** | **CT02** |
| ------------------------------ | -------- | -------- |
| Lista vazia                    | S        | N        |
| ---                            | ---      | ---      |
| Lista com registros            | N        | S        |
| ---                            | ---      | ---      |
| Exibir mensagem de lista vazia | S        | N        |
| ---                            | ---      | ---      |
| Exibir tabela de pacientes     | N        | S        |
| ---                            | ---      | ---      |

## **Casos de Teste**

### **CT01 - Lista vazia**

Pré-condição:

- Não existem pacientes cadastrados.

Resultado esperado:

- Exibição de mensagem informando que não existem pacientes cadastrados.

### **CT02 - Lista com registros**

Pré-condição:

- Existem pacientes cadastrados.

Resultado esperado:

- Exibição da tabela de pacientes.

## **Relatório de Execução**

### **Tela testada**

<http://localhost:8080/pacientes/lista>

### **Resultado Esperado**

- Exibir tabela contendo os pacientes cadastrados.

### **Resultado Obtido**

- A tabela foi exibida corretamente.
- Os registros cadastrados foram apresentados.

### **Status**

Passou

# **UI 2 - Lista de Medicamentos (Particionamento de Equivalência)**

## **Tela**

/medicamentos/lista.jsp

## **Particionamento de Equivalência**

| **Classe**          | **Tipo** |
| ------------------- | -------- |
| Medicamento Ativo   | Válida   |
| ---                 | ---      |
| Medicamento Inativo | Válida   |
| ---                 | ---      |

## **Casos de Teste**

### **CT01 - Medicamento Ativo**

Pré-condição:

- Existe medicamento com status Ativo.

Resultado esperado:

- Exibição do badge verde.
- Exibição do texto "Ativo".

### **CT02 - Medicamento Inativo**

Pré-condição:

- Existe medicamento com status Inativo.

Resultado esperado:

- Exibição do badge vermelho.
- Exibição do texto "Inativo".

## **Relatório de Execução**

### **Tela testada**

<http://localhost:8080/medicamentos/lista>

### **Resultado Esperado**

- Exibição do badge de status ativo.

### **Resultado Obtido**

- Badge de status ativo exibido corretamente na tela.

### **Status**

Passou  


----------------------------

# Documentação dos Testes (Robot Framework)

**Visão Geral**
- **Projeto:** Testes automatizados em Robot Framework usando `SeleniumLibrary`.
- **Relatório gerado:** [report.html](report.html#L1)

**Suites e Casos de Teste**

- **[teste/teste.robot](teste/teste.robot#L1)**
  - **CT01 Lista Vazia**: Pré-condição: Não existem pacientes cadastrados.
    - Ações: abrir `${URL}` → verificar texto `Não existem pacientes cadastrados` → fechar navegador
  - **CT02 Lista Com Registros**: Pré-condição: Existem pacientes cadastrados.
    - Ações: abrir `${URL}` → verificar existência da tabela `//table[@id="tabela-pacientes"]` → fechar navegador
  - (contém também casos duplicados de medicamentos — ver suite abaixo)

- **[teste/medicamentos.robot](teste/medicamentos.robot#L1)**
  - **CT01 Medicamento Ativo**: Pré-condição: Existe medicamento com status Ativo.
    - Ações: abrir `${URL}` → verificar presença de `//span[contains(@class,"badge") and contains(text(),"Ativo")]` → fechar navegador
  - **CT02 Medicamento Inativo**: Pré-condição: Existe medicamento com status Inativo.
    - Ações: abrir `${URL}` → verificar presença de `//span[contains(@class,"badge") and contains(text(),"Inativo")]` → fechar navegador

- **[teste/pacientes.robot](teste/pacientes.robot#L1)**
  - **CT01 Pacientes Com Login Correto**
    - Ações: abrir `${LOGIN_URL}` → inserir `identificador` e `senha` → clicar em submit → navegar para `${PACIENTES_URL}` → verificar `Location` contém `pacientes` → fechar navegador

**Como usar este documento na wiki**
- Opção 1 — Colar conteúdo: abra `ROBOT_DOC.md` e cole o conteúdo numa nova página Markdown da wiki.
- Opção 2 — Upload de arquivo: se a wiki permite upload de arquivos, faça upload do arquivo `ROBOT_DOC.md` e vincule-o onde desejar.

**Observações e recomendações**
- **Logs e evidências:** para resultados e screenshots use o arquivo [report.html](report.html#L1) e `log.html` gerados pelo Robot Framework.
- **Credenciais:** o arquivo `teste/pacientes.robot` contém uma senha de teste (`K539167@`). Remova ou anote que é credencial de teste antes de publicar.
- **Sugestão:** incluir uma seção de `How to run` com comandos (ex.: `robot -d output teste/`) se desejar que a wiki também explique como gerar os relatórios.

**Exemplo rápido: comando para executar os testes**

```powershell
cd caminho/para/robot-tests
robot -d output teste/
```

---
Gerado automaticamente a partir dos arquivos do repositório. Ajustes manuais podem ser feitos na wiki após a importação.


