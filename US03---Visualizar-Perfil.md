---

| **ID** | 3.1 |
|---------|-----|
| **Título** | Visualizar Perfil |
| **Prioridade** | Alta |
| **Rastreabilidade** | US03 |
| **Pré-Condições** | Usuário autenticado |

### Passos

**DADO** que sou um usuário autenticado  
**QUANDO** eu envio uma requisição **GET** para `/api/users/profile` com token válido  
**ENTÃO** o sistema deve retornar meus dados completos (sem senha)

**Pós-Condições:** Dados do usuário exibidos com sucesso

---

| **ID** | 3.2 |
|---------|-----|
| **Título** | Acesso ao Perfil sem token |
| **Prioridade** | Alta |
| **Rastreabilidade** | US03 |
| **Pré-Condições** | Usuário não autenticado |

### Passos

**DADO** que não estou autenticado  
**QUANDO** eu tento acessar o perfil sem token  
**ENTÃO** o sistema deve retornar erro **401** com mensagem `"Token não fornecido"`

**Pós-Condições:** Perfil não acessado

---

| **ID** | 3.3 |
|---------|-----|
| **Título** | Acesso ao Perfil com token inválido ou expirado |
| **Prioridade** | Alta |
| **Rastreabilidade** | US03 |
| **Pré-Condições** | Usuário autenticado com token inválido |

### Passos

**DADO** que estou autenticado  
**QUANDO** eu envio um token inválido ou expirado  
**ENTÃO** o sistema deve retornar erro **401** com mensagem `"Token inválido"`

**Pós-Condições:** Perfil não acessado

---
## Evidências de Execução: US03-Visualizar Perfil

| **ID do Caso** | **Data** | **Versão / Sprint** | **Ambiente** | **Resultado** | **Evidência** |
|----------------|-----------|---------------------|---------------|----------------|----------------|
| 3.1 | 31/10/2025 | Sprint 5 | Swagger| ✅ Sucesso | ![Print sucesso](https://github.com/acnscoelho/ppp-gestao-gastos-domesticos-api/blob/main/docs/evidencias/US03_Visualizar_Perfil/us03_dados_usuario_exibidos.jpg?raw=true) |
| 3.2 | 31/10/2025 | Sprint 5 | Swagger| ❌ Falha | ![Print sucesso](https://github.com/acnscoelho/ppp-gestao-gastos-domesticos-api/blob/main/docs/evidencias/US03_Visualizar_Perfil/us03_token_nao_fornecido.jpg?raw=true) |
| 3.3 | 31/10/2025 | Sprint 5 | Swagger| ❌ Falha | ![Erro email duplicado](https://github.com/acnscoelho/ppp-gestao-gastos-domesticos-api/blob/main/docs/evidencias/US03_Visualizar_Perfil/us03_token_invalido.jpg?raw=true) |
---