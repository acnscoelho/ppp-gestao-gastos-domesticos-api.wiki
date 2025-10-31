---

| **ID** | 16.1 |
|---------|------|
| **Título** | Cadastrar Receita |
| **Prioridade** | Alta |
| **Rastreabilidade** | US16 |
| **Pré-Condições** | Usuário autenticado sem receita cadastrada |

### Passos

**DADO** que sou um usuário autenticado sem receita cadastrada  
**QUANDO** eu envio uma requisição **POST** para `/api/revenues` com `currentValue` válido  
**ENTÃO** o sistema deve criar minha receita com `usedValue = 0` e `availableValue = currentValue`

**Pós-Condições:** Receita criada com sucesso

---

| **ID** | 16.2 |
|---------|------|
| **Título** | Cadastrar Receita |
| **Prioridade** | Alta |
| **Rastreabilidade** | US16 |
| **Pré-Condições** | Usuário autenticado com receita já cadastrada |

### Passos

**DADO** que sou um usuário autenticado e já tenho receita cadastrada  
**QUANDO** eu tento criar uma nova receita  
**ENTÃO** o sistema deve retornar erro **400** com mensagem `"Usuário já possui receita registrada"`

**Pós-Condições:** Nenhuma nova receita criada

---

| **ID** | 16.3 |
|---------|------|
| **Título** | Cadastrar Receita |
| **Prioridade** | Alta |
| **Rastreabilidade** | US16 |
| **Pré-Condições** | Usuário autenticado |

### Passos

**DADO** que sou um usuário autenticado  
**QUANDO** eu tento criar receita com `currentValue` negativo  
**ENTÃO** o sistema deve retornar erro **400** com mensagem de validação

**Pós-Condições:** Receita não criada

---
