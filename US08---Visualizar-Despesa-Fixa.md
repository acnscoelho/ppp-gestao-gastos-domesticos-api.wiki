---

| **ID** | 8.1 |
|---------|-----|
| **Título** | Visualizar Despesa Fixa |
| **Prioridade** | Alta |
| **Rastreabilidade** | US08 |
| **Pré-Condições** | Existir uma despesa fixa cadastrada com ID específico |

### Passos

**DADO** que existe uma despesa fixa com ID específico  
**QUANDO** eu envio uma requisição **GET** para `/api/expenses/fixed/:id`  
**ENTÃO** o sistema deve retornar os detalhes completos da despesa  

**Pós-Condições:** Detalhes da despesa exibidos com sucesso

---

| **ID** | 8.2 |
|---------|-----|
| **Título** | Visualizar Despesa Fixa inexistente |
| **Prioridade** | Alta |
| **Rastreabilidade** | US08 |
| **Pré-Condições** | Despesa fixa com ID informado não existente |

### Passos

**DADO** que não existe despesa fixa com o ID informado  
**QUANDO** eu tento visualizar uma despesa inexistente  
**ENTÃO** o sistema deve retornar erro **404** com mensagem `"Despesa não encontrada"`

**Pós-Condições:** Nenhuma despesa exibida

---
