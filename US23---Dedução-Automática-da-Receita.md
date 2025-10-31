---

| **ID** | 23.1 |
|---------|------|
| **Título** | Dedução Automática da Receita |
| **Prioridade** | Alta |
| **Rastreabilidade** | US23 |
| **Pré-Condições** | Receita com `availableValue = 1000` |

### Passos

**DADO** que tenho `availableValue = 1000` e faço pagamento de `300`  
**QUANDO** o pagamento é processado  
**ENTÃO** `usedValue` deve aumentar em `300` e `availableValue` deve diminuir para `700`

**Pós-Condições:** Receita atualizada automaticamente

---
