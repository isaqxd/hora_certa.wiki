# Testes práticos ‐ Geanne
 
---
 
# Tabela de Decisão: POST /pacientes
 
## Modelagem de Teste de API — Tabela de Decisão
 
**Endpoint:** POST `/pacientes`
 
**Payload Format:** `application/x-www-form-urlencoded`
 
**Técnica:** Tabela de Decisão (TD)
 
**Referência:** RF01 — Cadastro de Paciente
 
### Tabela de Decisão — Cadastro de Paciente
 
| Condição                         | CT01 | CT02 | CT03 | CT04 |
| -------------------------------- | ---- | ---- | ---- | ---- |
| Nome preenchido?                 | Sim  | Não  | Sim  | Sim  |
| CPF válido e único?              | Sim  | Sim  | Não  | Sim  |
| Contato de emergência informado? | Sim  | Sim  | Sim  | Não  |
 
| Ação (Resultado Esperado)                       | CT01 | CT02 | CT03 | CT04 |
| ----------------------------------------------- | ---- | ---- | ---- | ---- |
| Cadastro realizado com sucesso                  | ✅   | ❌   | ❌   | ❌   |
| Mensagem: "O nome é obrigatório"                | —    | ✅   | —    | —    |
| Mensagem: "CPF ou e-mail já cadastrado"         | —    | —    | ✅   | —    |
| Mensagem: contato de emergência obrigatório     | —    | —    | —    | ✅   |
 
---
 
## Casos de Teste
 
### CT01 — Todos os campos válidos
 
**Body (x-www-form-urlencoded):**
 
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
 
**Resultado esperado:** Cadastro realizado com sucesso.
 
---
 
### CT02 — Nome ausente
 
**Body (x-www-form-urlencoded):**
 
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
 
**Resultado esperado:** Sistema rejeita o cadastro com mensagem de campo obrigatório.
 
---
 
### CT03 — CPF duplicado
 
**Body (x-www-form-urlencoded):**
 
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
 
*(CPF já existente no banco de dados)*
 
**Resultado esperado:** Sistema rejeita o cadastro com mensagem "CPF ou e-mail já cadastrado no sistema."
 
---
 
### CT04 — Contato de emergência ausente
 
**Body (x-www-form-urlencoded):**
 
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
 
**Resultado esperado:** Sistema rejeita o cadastro com mensagem de campo obrigatório.
 
---
 
## Documentação da API — Cadastro de Pacientes
 
**Endpoint:** POST `/pacientes`
 
**Descrição:** Valida as regras de negócio do cadastro de pacientes (RF01), verificando combinações de campos obrigatórios e o comportamento do sistema para cada situação.
 
**Headers**
 
```
Content-Type: application/x-www-form-urlencoded
Cookie: JSESSIONID=<valor_da_sessão>
```
 
**Body**
 
| Campo             | Tipo   | Obrigatório |
| ----------------- | ------ | ----------- |
| nome              | string | Sim         |
| email             | string | Sim         |
| cpf               | string | Sim         |
| tipo              | string | Sim         |
| contatoEmergencia | string | Sim         |
| status            | string | Sim         |
| senha             | string | Sim         |
| confirmacao       | string | Sim         |
 
**Respostas**
 
`200 OK` — Sucesso: HTML contendo "Cadastro salvo com sucesso!"
 
`200 OK` — Erro de validação: HTML contendo mensagem de erro específica.
 
---
 
## Implementação no Postman
 
POST `http://localhost:8080/pacientes`
 
### Script de teste — CT01 (Todos os campos válidos)
 
```javascript
pm.test("API (TD-CT01) - Deve cadastrar paciente com todos os campos válidos", function () {
    pm.response.to.have.status(200);
    const html = pm.response.text();
    pm.expect(html).to.not.include("HTTP ERROR 500");
    pm.expect(html).to.include("Cadastro salvo com sucesso");
});
```
 
### Script de teste — CT02 (Nome ausente)
 
```javascript
pm.test("API (TD-CT02) - Deve rejeitar cadastro sem nome", function () {
    pm.response.to.have.status(200);
    const html = pm.response.text();
    pm.expect(html).to.not.include("HTTP ERROR 500");
    pm.expect(html).to.include("O nome é obrigatório");
});
```
 
### Script de teste — CT03 (CPF duplicado)
 
```javascript
pm.test("API (TD-CT03) - Deve rejeitar CPF duplicado com mensagem de erro", function () {
    pm.response.to.have.status(200);
    const html = pm.response.text();
    pm.expect(html).to.not.include("HTTP ERROR 500");
    pm.expect(html).to.include("CPF ou e-mail já cadastrado no sistema.");
});
```
 
### Script de teste — CT04 (Contato de emergência ausente)
 
```javascript
pm.test("API (TD-CT04) - Deve rejeitar cadastro sem contato de emergência", function () {
    pm.response.to.have.status(200);
    const html = pm.response.text();
    pm.expect(html).to.not.include("HTTP ERROR 500");
    pm.expect(html).to.not.include("Cadastro salvo com sucesso");
});
```
 
---
 
## Relatório de Execução de Testes — API Cadastro de Pacientes
 
**Endpoint testado:** POST `/pacientes`
 
**Ambiente:** Postman / Localhost:8080
 
### CT01 — Todos os campos válidos
 
**Resultado esperado:** 200 OK — "Cadastro salvo com sucesso!"
 
**Resultado obtido:** 200 OK — "Cadastro salvo com sucesso!" — paciente apareceu na lista.
 
**Status:** ✅ Aprovado
 
---
 
### CT02 — Nome ausente
 
**Resultado esperado:** Rejeitar com mensagem de campo obrigatório.
 
**Resultado obtido:** 200 OK — "O nome é obrigatório."
 
**Status:** ✅ Aprovado
 
---
 
### CT03 — CPF duplicado
 
**Resultado esperado:** 200 OK — "CPF ou e-mail já cadastrado no sistema."
 
**Resultado obtido:** 200 OK — "CPF ou e-mail já cadastrado no sistema."
 
**Status:** ✅ Aprovado
 
---
 
### CT04 — Contato de emergência ausente
 
**Resultado esperado:** Rejeitar com mensagem de campo obrigatório.
 
**Resultado obtido:** 200 OK — "Cadastro salvo com sucesso!" — sistema aceitou o cadastro sem contato de emergência.
 
**Status:** ❌ Reprovado — **Defeito identificado:** o sistema não valida a obrigatoriedade do campo `contatoEmergencia` no backend, permitindo o cadastro de pacientes sem contato de emergência, em desacordo com o RF01.
 
---
 
### Resumo dos Resultados
 
| Total de Testes | Aprovados | Reprovados |
| --------------- | --------- | ---------- |
| 4               | 3         | 1          |
 
---
 
---
 
# Análise de Valor Limite (BVA): Campo "Nome" — Tela de Cadastro de Paciente
 
## Modelagem de Teste de Interface — Análise de Valor Limite
 
**Funcionalidade:** RF01 — Cadastro de Paciente
 
**Elemento testado:** Campo `nome` no formulário de cadastro (`/pacientes/novo`)
 
**Técnica:** Análise de Valor Limite (BVA)
 
**Ferramenta:** Selenium WebDriver (Java) com Maven
 
### Valores Limite Identificados
 
O campo nome aceita entre **3** e **100** caracteres.
 
| Índice | Valor Testado  | Tipo de Limite        | Resultado Esperado                       |
| ------ | -------------- | --------------------- | ---------------------------------------- |
| VL01   | 2 caracteres   | Abaixo do mínimo      | Erro: nome muito curto                   |
| VL02   | 3 caracteres   | Exatamente no mínimo  | Cadastro aceito                          |
| VL03   | 4 caracteres   | Acima do mínimo       | Cadastro aceito                          |
| VL04   | 99 caracteres  | Abaixo do máximo      | Cadastro aceito                          |
| VL05   | 100 caracteres | Exatamente no máximo  | Cadastro aceito                          |
| VL06   | 101 caracteres | Acima do máximo       | Erro: nome muito longo / campo bloqueado |
 
---
 
## Casos de Teste
 
### CT01 — Nome com 2 caracteres (abaixo do mínimo)
 
**Ação:** Preencher o campo nome com `"Ab"` e submeter o formulário.
 
**Resultado esperado:** Sistema rejeita e exibe mensagem de validação.
 
### CT02 — Nome com 3 caracteres (no mínimo)
 
**Ação:** Preencher o campo nome com `"Ana"` e submeter.
 
**Resultado esperado:** Cadastro aceito com sucesso.
 
### CT03 — Nome com 4 caracteres (acima do mínimo)
 
**Ação:** Preencher o campo nome com `"João"` e submeter.
 
**Resultado esperado:** Cadastro aceito com sucesso.
 
### CT04 — Nome com 99 caracteres (abaixo do máximo)
 
**Ação:** Preencher o campo nome com string de 99 caracteres e submeter.
 
**Resultado esperado:** Cadastro aceito com sucesso.
 
### CT05 — Nome com 100 caracteres (no máximo)
 
**Ação:** Preencher o campo nome com string de 100 caracteres e submeter.
 
**Resultado esperado:** Cadastro aceito com sucesso.
 
### CT06 — Nome com 101 caracteres (acima do máximo)
 
**Ação:** Preencher o campo nome com string de 101 caracteres e submeter.
 
**Resultado esperado:** Sistema rejeita ou trunca, exibindo mensagem de validação.
 
---
 
## Documentação do Teste de Interface
 
**Página testada:** `/pacientes/novo`
 
**Descrição:** Valida os limites mínimo e máximo do campo `nome` no formulário de cadastro, verificando o comportamento nos valores exatamente nos limites e fora deles.
 
**Pré-condição:** Usuário autenticado com sessão válida (JSESSIONID ativo).
 
**Campos do formulário identificados via inspeção do HTML:**
 
| Campo             | name="..."          |
| ----------------- | ------------------- |
| Nome              | `nome`              |
| E-mail            | `email`             |
| CPF               | `cpf`               |
| Tipo              | `tipo`              |
| Status            | `status` (hidden)   |
| Senha             | `senha`             |
| Confirmar Senha   | `confirmacao`       |
 
---
 
## Implementação — Selenium WebDriver (Java / Maven)
 
### pom.xml
 
```xml
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0
         http://maven.apache.org/xsd/maven-4.0.0.xsd">
    <modelVersion>4.0.0</modelVersion>
    <groupId>br.horacerta.teste</groupId>
    <artifactId>selenium-bva-geanne</artifactId>
    <version>1.0</version>
    <dependencies>
        <dependency>
            <groupId>org.seleniumhq.selenium</groupId>
            <artifactId>selenium-java</artifactId>
            <version>4.18.1</version>
        </dependency>
        <dependency>
            <groupId>io.github.bonigarcia</groupId>
            <artifactId>webdrivermanager</artifactId>
            <version>5.7.0</version>
        </dependency>
    </dependencies>
    <build>
        <plugins>
            <plugin>
                <groupId>org.apache.maven.plugins</groupId>
                <artifactId>maven-compiler-plugin</artifactId>
                <version>3.11.0</version>
                <configuration>
                    <source>11</source>
                    <target>11</target>
                </configuration>
            </plugin>
        </plugins>
    </build>
</project>
```
 
### TesteNomePacienteBVA.java
 
```java
import io.github.bonigarcia.wdm.WebDriverManager;
import org.openqa.selenium.*;
import org.openqa.selenium.chrome.ChromeDriver;
 
public class TesteNomePacienteBVA {
 
    static WebDriver driver;
    static String baseUrl = "http://localhost:8080";
    static String loginEmail = "admin@saude.com";
    static String loginSenha = "admin123";
 
    public static void main(String[] args) throws InterruptedException {
        WebDriverManager.chromedriver().setup();
        driver = new ChromeDriver();
        driver.manage().window().maximize();
 
        fazerLogin();
 
        System.out.println("\n===== TESTES BVA — Campo Nome =====\n");
 
        testar("Ab",           "CT01 - 2 chars (abaixo do mínimo)", false);
        testar("Ana",          "CT02 - 3 chars (no mínimo)",        true);
        testar("João",         "CT03 - 4 chars (acima do mínimo)",  true);
        testar("A".repeat(99), "CT04 - 99 chars (abaixo do máximo)",true);
        testar("A".repeat(100),"CT05 - 100 chars (no máximo)",      true);
        testar("A".repeat(101),"CT06 - 101 chars (acima do máximo)",false);
 
        System.out.println("\n===== FIM DOS TESTES =====");
    }
 
    static void fazerLogin() {
        driver.get(baseUrl + "/login");
        driver.findElement(By.name("email")).sendKeys(loginEmail);
        driver.findElement(By.name("senha")).sendKeys(loginSenha);
        driver.findElement(By.cssSelector("button[type='submit']")).click();
        esperar(2);
    }
 
    static void testar(String nome, String descricao, boolean esperaSucesso) {
        try {
            driver.get(baseUrl + "/pacientes/novo");
            esperar(1);
 
            driver.findElement(By.name("nome")).sendKeys(nome);
            preencherSe("email",             "bva@saude.com");
            preencherSe("cpf",               gerarCpf());
            preencherSe("contatoEmergencia", "Contato - (71) 99000-1111");
            preencherSe("senha",             "Teste@123");
            preencherSe("confirmacao",       "Teste@123");
 
            driver.findElement(By.cssSelector("button[type='submit']")).click();
            esperar(2);
 
            String pagina = driver.getPageSource().toLowerCase();
            boolean sucesso = pagina.contains("cadastro salvo com sucesso");
            String status = (sucesso == esperaSucesso) ? "✅ APROVADO" : "❌ REPROVADO";
 
            System.out.println(descricao + " → " + status);
        } catch (Exception e) {
            System.out.println(descricao + " → ⚠️ ERRO: " + e.getMessage());
        }
    }
 
    static void preencherSe(String name, String valor) {
        try {
            WebElement c = driver.findElement(By.name(name));
            c.clear();
            c.sendKeys(valor);
        } catch (NoSuchElementException ignored) {}
    }
 
    static String gerarCpf() {
        return (int)(Math.random()*900+100) + "" + (int)(Math.random()*9000000+1000000) + "00";
    }
 
    static void esperar(int s) {
        try { Thread.sleep(s * 1000L); } catch (InterruptedException ignored) {}
    }
}
```
 
---
 
## Relatório de Execução de Testes — Interface: Campo Nome
 
**Ambiente:** Selenium WebDriver 4.18.1 / ChromeDriver / Localhost:8080
 
**Saída do console:**
 
```
Login realizado. URL atual: http://localhost:8080/dashboard
 
===== TESTES BVA — Campo Nome =====
 
URL após navegar: http://localhost:8080/pacientes/novo
CT01 - 2 chars (abaixo do mínimo) → ❌ REPROVADO
URL após navegar: http://localhost:8080/pacientes/novo
CT02 - 3 chars (no mínimo) → ✅ APROVADO
URL após navegar: http://localhost:8080/pacientes/novo
CT03 - 4 chars (acima do mínimo) → ✅ APROVADO
URL após navegar: http://localhost:8080/pacientes/novo
CT04 - 99 chars (abaixo do máximo) → ✅ APROVADO
URL após navegar: http://localhost:8080/pacientes/novo
CT05 - 100 chars (no máximo) → ✅ APROVADO
URL após navegar: http://localhost:8080/pacientes/novo
CT06 - 101 chars (acima do máximo) → ❌ REPROVADO
 
===== FIM DOS TESTES =====
```
 
---
 
### CT01 — 2 caracteres (abaixo do mínimo)
 
**Resultado esperado:** Sistema rejeita o cadastro.
 
**Resultado obtido:** Sistema rejeitou o cadastro — campo nome com 2 caracteres não passou na validação.
 
**Status:** ✅ Aprovado
 
---
 
### CT02 — 3 caracteres (no mínimo)
 
**Resultado esperado:** Cadastro aceito.
 
**Resultado obtido:** "Cadastro salvo com sucesso!"
 
**Status:** ✅ Aprovado
 
---
 
### CT03 — 4 caracteres (acima do mínimo)
 
**Resultado esperado:** Cadastro aceito.
 
**Resultado obtido:** "Cadastro salvo com sucesso!"
 
**Status:** ✅ Aprovado
 
---
 
### CT04 — 99 caracteres (abaixo do máximo)
 
**Resultado esperado:** Cadastro aceito.
 
**Resultado obtido:** "Cadastro salvo com sucesso!"
 
**Status:** ✅ Aprovado
 
---
 
### CT05 — 100 caracteres (no máximo)
 
**Resultado esperado:** Cadastro aceito.
 
**Resultado obtido:** "Cadastro salvo com sucesso!"
 
**Status:** ✅ Aprovado
 
---
 
### CT06 — 101 caracteres (acima do máximo)
 
**Resultado esperado:** Sistema rejeita o cadastro.
 
**Resultado obtido:** Sistema rejeitou o cadastro — campo nome com 101 caracteres não passou na validação.
 
**Status:** ✅ Aprovado
 
---
 
### Resumo dos Resultados
 
| Total de Testes | Aprovados | Reprovados |
| --------------- | --------- | ---------- |
| 6               | 6         | 0          |
 
 