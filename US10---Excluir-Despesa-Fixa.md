---

| **ID** | 10.1 |
|---------|------|
| **Título** | Excluir Despesa Fixa |
| **Prioridade** | Alta |
| **Rastreabilidade** | US10 |
| **Pré-Condições** | Usuário autenticado |

### Passos

**DADO** que sou um usuário autenticado  
**QUANDO** eu envio uma requisição **DELETE** para `/api/expenses/fixed/:id`  
**ENTÃO** o sistema deve excluir a despesa e todos os pagamentos relacionados  

**Pós-Condições:** Despesa e pagamentos relacionados excluídos com sucesso

---

| **ID** | 10.2 |
|---------|------|
| **Título** | Excluir Despesa Fixa com pagamentos associados |
| **Prioridade** | Alta |
| **Rastreabilidade** | US10 |
| **Pré-Condições** | Despesa possuir pagamentos associados |

### Passos

**DADO** que a despesa tem pagamentos associados  
**QUANDO** eu excluo a despesa  
**ENTÃO** o sistema deve estornar os valores na receita dos usuários que pagaram  

**Pós-Condições:** Valores estornados corretamente

---
