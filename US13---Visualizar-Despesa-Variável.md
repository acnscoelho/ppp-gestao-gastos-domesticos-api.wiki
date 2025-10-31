---

| **ID** | 13.1 |
|---------|------|
| **Título** | Visualizar Despesa Variável |
| **Prioridade** | Alta |
| **Rastreabilidade** | US13 |
| **Pré-Condições** | Existir uma despesa variável cadastrada com ID específico |

### Passos

**DADO** que existe uma despesa variável com ID específico  
**QUANDO** eu envio uma requisição **GET** para `/api/expenses/variable/:id`  
**ENTÃO** o sistema deve retornar os detalhes completos da despesa  

**Pós-Condições:** Detalhes da despesa exibidos com sucesso

---

| **ID** | 13.2 |
|---------|------|
| **Título** | Visualizar Despesa Variável inexistente |
| **Prioridade** | Alta |
| **Rastreabilidade** | US13 |
| **Pré-Condições** | Despesa variável com ID informado não existente |

### Passos

**DADO** que não existe despesa variável com o ID informado  
**QUANDO** eu tento visualizar uma despesa inexistente  
**ENTÃO** o sistema deve retornar erro **404**  

**Pós-Condições:** Nenhuma despesa exibida

---
