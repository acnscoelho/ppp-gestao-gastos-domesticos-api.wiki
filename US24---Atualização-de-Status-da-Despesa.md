---

| **ID** | 24.1 |
|---------|------|
| **Título** | Atualização de Status da Despesa |
| **Prioridade** | Alta |
| **Rastreabilidade** | US24 |
| **Pré-Condições** | Despesa com `value = 1000` e `paidValue = 0` |

### Passos

**DADO** que uma despesa tem `value = 1000` e `paidValue = 0`  
**QUANDO** eu faço pagamento de `1000`  
**ENTÃO** o status deve mudar para `"Pago"` e `remainingValue = 0`

**Pós-Condições:** Despesa marcada como paga

---

| **ID** | 24.2 |
|---------|------|
| **Título** | Atualização de Status da Despesa |
| **Prioridade** | Alta |
| **Rastreabilidade** | US24 |
| **Pré-Condições** | Despesa com `value = 1000` e `paidValue = 0` |

### Passos

**DADO** que uma despesa tem `value = 1000` e `paidValue = 0`  
**QUANDO** eu faço pagamento de `500`  
**ENTÃO** o status deve mudar para `"OK"`, `paidValue = 500` e `remainingValue = 500`

**Pós-Condições:** Status de despesa atualizado parcialmente

---
