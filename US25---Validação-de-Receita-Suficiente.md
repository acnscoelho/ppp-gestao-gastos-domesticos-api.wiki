---

| **ID** | 25.1 |
|---------|------|
| **Título** | Validação de Receita Suficiente |
| **Prioridade** | Alta |
| **Rastreabilidade** | US25 |
| **Pré-Condições** | Receita com `availableValue = 100` |

### Passos

**DADO** que tenho `availableValue = 100`  
**QUANDO** eu tento fazer pagamento de `150`  
**ENTÃO** o sistema deve impedir e retornar erro **400**

**Pós-Condições:** Pagamento não realizado por receita insuficiente

---
