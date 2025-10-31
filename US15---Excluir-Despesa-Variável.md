---

| **ID** | 15.1 |
|---------|------|
| **Título** | Excluir Despesa Variável |
| **Prioridade** | Alta |
| **Rastreabilidade** | US15 |
| **Pré-Condições** | Usuário autenticado |

### Passos

**DADO** que sou um usuário autenticado  
**QUANDO** eu envio uma requisição **DELETE** para `/api/expenses/variable/:id`  
**ENTÃO** o sistema deve excluir a despesa e todos os pagamentos relacionados  

**Pós-Condições:** Despesa e pagamentos relacionados excluídos com sucesso  

---
