---

| **ID** | 17.1 |
|---------|------|
| **Título** | Visualizar Receita |
| **Prioridade** | Alta |
| **Rastreabilidade** | US17 |
| **Pré-Condições** | Usuário autenticado com receita cadastrada |

### Passos

**DADO** que sou um usuário autenticado com receita cadastrada  
**QUANDO** eu envio uma requisição **GET** para `/api/revenues`  
**ENTÃO** o sistema deve retornar minha receita com todos os campos (`currentValue`, `previousValue`, `usedValue`, `availableValue`)

**Pós-Condições:** Receita exibida com sucesso

---

| **ID** | 17.2 |
|---------|------|
| **Título** | Visualizar Receita |
| **Prioridade** | Alta |
| **Rastreabilidade** | US17 |
| **Pré-Condições** | Usuário autenticado sem receita cadastrada |

### Passos

**DADO** que sou um usuário autenticado sem receita cadastrada  
**QUANDO** eu tento visualizar minha receita  
**ENTÃO** o sistema deve retornar erro **404** com mensagem `"Receita não encontrada para este usuário"`

**Pós-Condições:** Nenhuma receita exibida

---
