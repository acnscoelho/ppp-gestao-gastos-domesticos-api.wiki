---

| **ID** | 34.1 |
|---------|------|
| **Título** | Dados do Dashboard via API |
| **Prioridade** | Alta |
| **Rastreabilidade** | US34 |
| **Pré-Condições** | Necessidade de dados em formato JSON |

### Passos

**DADO** que preciso de dados em JSON  
**QUANDO** eu envio uma requisição **GET** para `/api/dashboard/data`  
**ENTÃO** o sistema deve retornar dados do dashboard em formato JSON

**Pós-Condições:** Dados do dashboard retornados em JSON

---
