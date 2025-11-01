---

| **ID** | 2.1 |
|---------|-----|
| **Título** | Login de Usuário |
| **Prioridade** | Alta |
| **Rastreabilidade** | US02 |
| **Pré-Condições** | Usuário cadastrado |

### Passos

**DADO** que sou um usuário cadastrado  
**QUANDO** eu envio uma requisição **POST** para `/api/users/login` com `email` e `password` corretos  
**ENTÃO** o sistema deve autenticar minha conta e retornar meus dados com token JWT  

**Pós-Condições:** Usuário autenticado com sucesso

---

| **ID** | 2.2 |
|---------|-----|
| **Título** | Login de Usuário com senha incorreta |
| **Prioridade** | Alta |
| **Rastreabilidade** | US02 |
| **Pré-Condições** | Usuário cadastrado |

### Passos

**DADO** que sou um usuário cadastrado  
**QUANDO** eu tento fazer login com senha incorreta  
**ENTÃO** o sistema deve retornar erro **401** com mensagem `"Credenciais inválidas"`

**Pós-Condições:** Usuário não autenticado

---

| **ID** | 2.3 |
|---------|-----|
| **Título** | Login de Usuário com email inexistente |
| **Prioridade** | Alta |
| **Rastreabilidade** | US02 |
| **Pré-Condições** | Usuário não cadastrado |

### Passos

**DADO** que não sou cadastrado  
**QUANDO** eu tento fazer login com `email` não existente  
**ENTÃO** o sistema deve retornar erro **401** com mensagem `"Credenciais inválidas"`

**Pós-Condições:** Usuário não autenticado

---

## Evidências de Execução: US02-Login de Usuário

| **ID do Caso** | **Data** | **Versão / Sprint** | **Ambiente** | **Resultado** | **Evidência** |
|----------------|-----------|---------------------|---------------|----------------|----------------|
| 2.1 | 31/10/2025 | Sprint 5 | Swagger| ✅ Sucesso | ![Print sucesso](https://github.com/acnscoelho/ppp-gestao-gastos-domesticos-api/blob/main/docs/evidencias/US02_Login_de_Usuario/us02_login_sucesso.jpg?raw=true) |
| 2.2 | 31/10/2025 | Sprint 5 | Swagger| ✅ Sucesso | ![Print sucesso](https://github.com/acnscoelho/ppp-gestao-gastos-domesticos-api/blob/main/docs/evidencias/US02_Login_de_Usuario/us02_email_inexistente.jpg?raw=true) |
| 2.3 | 31/10/2025 | Sprint 5 | Swagger| ✅ Sucesso | ![Print sucesso](https://github.com/acnscoelho/ppp-gestao-gastos-domesticos-api/blob/main/docs/evidencias/US02_Login_de_Usuario/us02_credenciais_invalidasjpg.jpg?raw=true) |
---