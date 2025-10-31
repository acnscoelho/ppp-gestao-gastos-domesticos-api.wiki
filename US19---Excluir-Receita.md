---

| **ID** | 19.1 |
|---------|------|
| **Título** | Excluir Receita |
| **Prioridade** | Alta |
| **Rastreabilidade** | US19 |
| **Pré-Condições** | Usuário autenticado com receita sem valores utilizados (`usedValue = 0`) |

### Passos

**DADO** que sou um usuário autenticado com receita sem valores utilizados (`usedValue = 0`)  
**QUANDO** eu envio uma requisição **DELETE** para `/api/revenues`  
**ENTÃO** o sistema deve excluir minha receita

**Pós-Condições:** Receita excluída com sucesso

---

| **ID** | 19.2 |
|---------|------|
| **Título** | Excluir Receita |
| **Prioridade** | Alta |
| **Rastreabilidade** | US19 |
| **Pré-Condições** | Receita com `usedValue > 0` |

### Passos

**DADO** que tenho receita com `usedValue > 0`  
**QUANDO** eu tento excluir minha receita  
**ENTÃO** o sistema deve retornar erro **400** com mensagem `"Não é possível deletar receita com valores utilizados"`

**Pós-Condições:** Receita não excluída

---
