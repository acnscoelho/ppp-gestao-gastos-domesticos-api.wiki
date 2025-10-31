---

| **ID** | 30.1 |
|---------|------|
| **Título** | Excluir Pagamento |
| **Prioridade** | Alta |
| **Rastreabilidade** | US30 |
| **Pré-Condições** | Usuário autenticado |

### Passos

**DADO** que sou um usuário autenticado  
**QUANDO** eu envio uma requisição **DELETE** para `/api/payments/:id`  
**ENTÃO** o sistema deve excluir o pagamento e estornar o valor na receita

**Pós-Condições:** Pagamento excluído e valor estornado na receita

---
