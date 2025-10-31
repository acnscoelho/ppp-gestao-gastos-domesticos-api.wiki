---

| **ID** | 29.1 |
|---------|------|
| **Título** | Resumo de Pagamentos |
| **Prioridade** | Alta |
| **Rastreabilidade** | US29 |
| **Pré-Condições** | Pagamentos cadastrados |

### Passos

**DADO** que existem pagamentos cadastrados  
**QUANDO** eu envio uma requisição **GET** para `/api/payments/summary`  
**ENTÃO** o sistema deve retornar `totalPayments`, `totalAmount`, `byExpenseType`, `byMonth` e `averagePayment`

**Pós-Condições:** Resumo de pagamentos retornado com sucesso

---
