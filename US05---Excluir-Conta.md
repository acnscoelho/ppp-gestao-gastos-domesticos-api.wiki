---

| **ID** | 5.1 |
|---------|-----|
| **Título** | Excluir Conta |
| **Prioridade** | Alta |
| **Rastreabilidade** | US05 |
| **Pré-Condições** | Usuário autenticado |

### Passos

**DADO** que sou um usuário autenticado  
**QUANDO** eu envio uma requisição **DELETE** para `/api/users/profile`  
**ENTÃO** o sistema deve excluir minha conta e todos os dados relacionados

**Pós-Condições:** Conta e dados do usuário removidos

---
