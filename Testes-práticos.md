# Modelagem de Teste de API — Particionamento de Equivalência

### Endpoint
_**GET** `/dashboard`_

***
## Técnica Utilizada
### Particionamento de Equivalência
Partições de Equivalência
| Índice | Partição         | Descrição                     | Resultado Esperado        |
|--------|------------------|-------------------------------|---------------------------|
|P1      |Sessão inexistente|Usuário acessa sem autenticação|Redirecionamento para login|
|P2      |Sessão válida     |Usuário autenticado            |Dashboard carregado        |
### Casos de Teste
**CT01 — Sessão inexistente**   
Requisição sem cookie de sessão.

Resultado esperado:   
HTTP 302 Redirect para `/login`.

**CT02 — Sessão válida**   
Requisição contendo cookie `JSESSIONID` válido.   

Resultado esperado:   
HTTP 200 OK com conteúdo HTML do Dashboard.