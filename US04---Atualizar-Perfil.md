---

| **ID** | 4.1 |
|---------|-----|
| **Título** | Atualizar Perfil |
| **Prioridade** | Alta |
| **Rastreabilidade** | US04 |
| **Pré-Condições** | Usuário autenticado |

### Passos

**DADO** que sou um usuário autenticado  
**QUANDO** eu envio uma requisição **PUT** para `/api/users/profile` com novos dados válidos  
**ENTÃO** o sistema deve atualizar meus dados e retornar as informações atualizadas

**Pós-Condições:** Dados do usuário atualizados com sucesso

---

| **ID** | 4.2 |
|---------|-----|
| **Título** | Atualizar Perfil com email já existente |
| **Prioridade** | Alta |
| **Rastreabilidade** | US04 |
| **Pré-Condições** | Usuário autenticado |

### Passos

**DADO** que sou um usuário autenticado  
**QUANDO** eu tento atualizar meu email para um já existente  
**ENTÃO** o sistema deve retornar erro **400** com mensagem `"Email já está em uso"`

**Pós-Condições:** Dados do usuário não atualizados

---
## Evidências de Execução: US04-Atualizar Perfil

| **ID do Caso** | **Data** | **Versão / Sprint** | **Ambiente** | **Resultado** | **Evidência** |
|----------------|-----------|---------------------|---------------|----------------|----------------|
| 4.1 | 31/10/2025 | Sprint 5 | Swagger| ❌ Falha | ![Erro email duplicado](https://github.com/acnscoelho/ppp-gestao-gastos-domesticos-api/blob/main/docs/evidencias/US01_Registro_de_Usuario/injecao_de_codigo.jpg?raw=true) |
| 4.2 | 31/10/2025 | Sprint 5 | Swagger| ❌ Falha | ![Erro email duplicado](https://github.com/acnscoelho/ppp-gestao-gastos-domesticos-api/blob/main/docs/evidencias/US01_Registro_de_Usuario/injecao_de_codigo.jpg?raw=true) |

---
