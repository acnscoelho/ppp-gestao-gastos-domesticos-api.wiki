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
