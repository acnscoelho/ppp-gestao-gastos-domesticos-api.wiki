---

| **ID** | 9.1 |
|---------|-----|
| **Título** | Atualizar Despesa Fixa |
| **Prioridade** | Alta |
| **Rastreabilidade** | US09 |
| **Pré-Condições** | Usuário autenticado |

### Passos

**DADO** que sou um usuário autenticado  
**QUANDO** eu envio uma requisição **PUT** para `/api/expenses/fixed/:id` com dados válidos  
**ENTÃO** o sistema deve atualizar a despesa e retornar os dados atualizados  

**Pós-Condições:** Despesa atualizada com sucesso

---

| **ID** | 9.2 |
|---------|-----|
| **Título** | Atualizar Despesa Fixa inexistente |
| **Prioridade** | Alta |
| **Rastreabilidade** | US09 |
| **Pré-Condições** | Usuário autenticado |

### Passos

**DADO** que sou um usuário autenticado  
**QUANDO** eu tento atualizar uma despesa inexistente  
**ENTÃO** o sistema deve retornar erro **404** com mensagem `"Despesa não encontrada"`

**Pós-Condições:** Nenhuma despesa atualizada

---
