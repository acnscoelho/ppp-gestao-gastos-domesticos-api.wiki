---

| **ID** | 32.1 |
|---------|------|
| **Título** | Resumo Financeiro |
| **Prioridade** | Alta |
| **Rastreabilidade** | US32 |
| **Pré-Condições** | Existência de despesas e receitas cadastradas |

### Passos

**DADO** que existem despesas e receitas cadastradas  
**QUANDO** eu envio uma requisição **GET** para `/api/expenses/summary`  
**ENTÃO** o sistema deve retornar totais de despesas fixas, variáveis, receitas e situação final

**Pós-Condições:** Resumo financeiro retornado com sucesso

---
