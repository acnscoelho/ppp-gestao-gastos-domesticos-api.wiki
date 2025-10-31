---

| **ID** | 4.1 |
|---------|-----|
| **Título** | Atualizar Perfil |
| **Prioridade** | Alta |
| **Rastreabilidade** | US04 |
| **Pré-Condições** | Usuário autenticado |

### Passos

**DADO** que sou um usuário autenticado  
**QUANDO** eu envio uma requisição **PUT** para `/api/users/profile` com novos dados válidos  
**ENTÃO** o sistema deve atualizar meus dados e retornar as informações atualizadas

**Pós-Condições:** Dados do usuário atualizados com sucesso

---

| **ID** | 4.2 |
|---------|-----|
| **Título** | Atualizar Perfil com email já existente |
| **Prioridade** | Alta |
| **Rastreabilidade** | US04 |
| **Pré-Condições** | Usuário autenticado |

### Passos

**DADO** que sou um usuário autenticado  
**QUANDO** eu tento atualizar meu email para um já existente  
**ENTÃO** o sistema deve retornar erro **400** com mensagem `"Email já está em uso"`

**Pós-Condições:** Dados do usuário não atualizados

---
