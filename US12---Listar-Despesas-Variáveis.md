---

| **ID** | 12.1 |
|---------|------|
| **Título** | Listar Despesas Variáveis |
| **Prioridade** | Alta |
| **Rastreabilidade** | US12 |
| **Pré-Condições** | Existirem despesas variáveis cadastradas |

### Passos

**DADO** que existem despesas variáveis cadastradas  
**QUANDO** eu envio uma requisição **GET** para `/api/expenses/variable`  
**ENTÃO** o sistema deve retornar um array com todas as despesas variáveis  

**Pós-Condições:** Despesas variáveis listadas com sucesso

---
