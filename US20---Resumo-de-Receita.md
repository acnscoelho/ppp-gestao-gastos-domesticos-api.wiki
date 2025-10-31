---

| **ID** | 20.1 |
|---------|------|
| **Título** | Resumo de Receita |
| **Prioridade** | Alta |
| **Rastreabilidade** | US20 |
| **Pré-Condições** | Usuário autenticado |

### Passos

**DADO** que sou um usuário autenticado  
**QUANDO** eu envio uma requisição **GET** para `/api/revenues/summary`  
**ENTÃO** o sistema deve retornar estatísticas da minha receita

**Pós-Condições:** Resumo de receita exibido com sucesso

---
