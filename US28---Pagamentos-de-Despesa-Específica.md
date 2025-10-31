---

| **ID** | 28.1 |
|---------|------|
| **Título** | Pagamentos de Despesa Específica |
| **Prioridade** | Alta |
| **Rastreabilidade** | US28 |
| **Pré-Condições** | Despesa com pagamentos associados |

### Passos

**DADO** que uma despesa tem pagamentos associados  
**QUANDO** eu envio uma requisição **GET** para `/api/payments/expense/:expenseId`  
**ENTÃO** o sistema deve retornar todos os pagamentos daquela despesa

**Pós-Condições:** Pagamentos da despesa exibidos com sucesso

---
