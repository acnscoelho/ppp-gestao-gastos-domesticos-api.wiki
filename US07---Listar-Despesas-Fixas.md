---

| **ID** | 7.1 |
|---------|-----|
| **Título** | Listar Despesas Fixas |
| **Prioridade** | Média |
| **Rastreabilidade** | US07 |
| **Pré-Condições** | Existirem despesas fixas cadastradas |

### Passos

**DADO** que existem despesas fixas cadastradas  
**QUANDO** eu envio uma requisição **GET** para `/api/expenses/fixed`  
**ENTÃO** o sistema deve retornar um array com todas as despesas fixas  

**Pós-Condições:** Despesas fixas listadas com sucesso

---

| **ID** | 7.2 |
|---------|-----|
| **Título** | Listar Despesas Fixas quando não existem registros |
| **Prioridade** | Média |
| **Rastreabilidade** | US07 |
| **Pré-Condições** | Não existirem despesas fixas cadastradas |

### Passos

**DADO** que não existem despesas fixas cadastradas  
**QUANDO** eu envio uma requisição **GET** para `/api/expenses/fixed`  
**ENTÃO** o sistema deve retornar um array vazio  

**Pós-Condições:** Nenhuma despesa listada

---
