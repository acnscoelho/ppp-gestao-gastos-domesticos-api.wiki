---

| **ID** | 33.1 |
|---------|------|
| **Título** | Despesas por Tipo |
| **Prioridade** | Alta |
| **Rastreabilidade** | US33 |
| **Pré-Condições** | Despesas cadastradas |

### Passos

**DADO** que existem despesas cadastradas  
**QUANDO** eu envio uma requisição **GET** para `/api/expenses/type/:type` (`fixed` ou `variable`)  
**ENTÃO** o sistema deve retornar apenas despesas do tipo especificado

**Pós-Condições:** Despesas retornadas conforme tipo selecionado

---
