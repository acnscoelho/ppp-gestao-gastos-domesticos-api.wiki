---

| **ID** | 5.1 |
|---------|-----|
| **Título** | Excluir Conta |
| **Prioridade** | Alta |
| **Rastreabilidade** | US05 |
| **Pré-Condições** | Usuário autenticado |

### Passos

**DADO** que sou um usuário autenticado  
**QUANDO** eu envio uma requisição **DELETE** para `/api/users/profile`  
**ENTÃO** o sistema deve excluir minha conta e todos os dados relacionados

**Pós-Condições:** Conta e dados do usuário removidos

---
## Evidências de Execução: US04-Atualizar Perfil

| **ID do Caso** | **Data** | **Versão / Sprint** | **Ambiente** | **Resultado** | **Evidência** |
|----------------|-----------|---------------------|---------------|----------------|----------------|
| 5.1 | 31/10/2025 | Sprint 5 | Swagger| ✅ Sucesso | ![Print sucesso](https://github.com/acnscoelho/ppp-gestao-gastos-domesticos-api/blob/main/docs/evidencias/US05_Excluir_Conta/us05_usuario_excluido.jpg?raw=true) |
---