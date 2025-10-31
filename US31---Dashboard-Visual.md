---

| **ID** | 31.1 |
|---------|------|
| **Título** | Dashboard Visual |
| **Prioridade** | Alta |
| **Rastreabilidade** | US31 |
| **Pré-Condições** | Acesso ao dashboard |

### Passos

**DADO** que acesso o dashboard  
**QUANDO** eu envio uma requisição **GET** para `/api/dashboard`  
**ENTÃO** o sistema deve renderizar página HTML com gráficos, tabelas e resumo financeiro

**Pós-Condições:** Dashboard exibido corretamente

---
