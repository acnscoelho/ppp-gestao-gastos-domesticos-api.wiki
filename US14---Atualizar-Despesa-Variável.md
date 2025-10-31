---

| **ID** | 14.1 |
|---------|------|
| **Título** | Atualizar Despesa Variável |
| **Prioridade** | Alta |
| **Rastreabilidade** | US14 |
| **Pré-Condições** | Usuário autenticado |

### Passos

**DADO** que sou um usuário autenticado  
**QUANDO** eu envio uma requisição **PUT** para `/api/expenses/variable/:id` com dados válidos  
**ENTÃO** o sistema deve atualizar a despesa e retornar os dados atualizados  

**Pós-Condições:** Despesa variável atualizada com sucesso

---
