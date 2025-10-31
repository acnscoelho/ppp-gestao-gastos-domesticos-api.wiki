---

| **ID** | 27.1 |
|---------|------|
| **Título** | Visualizar Meus Pagamentos |
| **Prioridade** | Alta |
| **Rastreabilidade** | US27 |
| **Pré-Condições** | Usuário autenticado |

### Passos

**DADO** que sou um usuário autenticado  
**QUANDO** eu envio uma requisição **GET** para `/api/payments/user/me`  
**ENTÃO** o sistema deve retornar apenas meus pagamentos

**Pós-Condições:** Pagamentos do usuário exibidos com sucesso

---
