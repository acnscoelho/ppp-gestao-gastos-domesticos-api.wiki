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
