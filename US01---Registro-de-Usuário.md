---

| **ID** | 1.1 |
|---------|-----|
| **Título** | Registro de Usuário |
| **Prioridade** | Alta |
| **Rastreabilidade** | US01 |
| **Pré-Condições** | - |

### Passos

**DADO** que sou um usuário não cadastrado  
**QUANDO** eu envio uma requisição **POST** para `/api/users/register` com `name`, `email` e `password` válidos  
**ENTÃO** o sistema deve criar minha conta, retornar meus dados (sem senha) e um token JWT  

**Pós-Condições:** Usuário criado com sucesso
---

## Evidências de Execução

| **Data** | **Versão / Sprint** | **Ambiente** | **Resultado** | **Evidência** |
|-----------|---------------------|---------------|----------------|----------------|
| 31/10/2025 | Sprint 01 | Swagger | ✅ Sucesso | ![Descrição do print](link_ou_upload_da_imagem) |
| 31/10/2025 | Sprint 01 | Swagger | ❌ Falha | ![Descrição do erro](link_ou_upload_da_imagem) |
---

| **ID** | 1.2 |
|---------|-----|
| **Título** | Registro de Usuário com email já existente |
| **Prioridade** | Alta |
| **Rastreabilidade** | US01 |
| **Pré-Condições** | - |

### Passos

**DADO** que sou um usuário não cadastrado  
**QUANDO** eu tento me registrar com um `email` já existente  
**ENTÃO** o sistema deve retornar erro **400** com mensagem `"Email já está em uso"`

**Pós-Condições:** Usuário não cadastrado

---

| **ID** | 1.3 |
|---------|-----|
| **Título** | Registro de Usuário com campos obrigatórios ausentes |
| **Prioridade** | Alta |
| **Rastreabilidade** | US01 |
| **Pré-Condições** | - |

### Passos

**DADO** que sou um usuário não cadastrado  
**QUANDO** eu tento me registrar sem preencher campos obrigatórios (`name`, `email`, `password`)  
**ENTÃO** o sistema deve retornar erro **400** com mensagem de validação

**Pós-Condições:** Usuário não cadastrado

---

| **ID** | 1.4 |
|---------|-----|
| **Título** | Registro de Usuário com senha menor que 6 caracteres |
| **Prioridade** | Alta |
| **Rastreabilidade** | US01 |
| **Pré-Condições** | - |

### Passos

**DADO** que sou um usuário não cadastrado  
**QUANDO** eu tento me registrar com uma senha menor que 6 caracteres  
**ENTÃO** o sistema deve retornar erro **400** com mensagem de validação

**Pós-Condições:** Usuário não cadastrado

---

| **ID** | 1.5 |
|---------|-----|
| **Título** | Injeção de código |
| **Prioridade** | Alta |
| **Rastreabilidade** | US01 |
| **Pré-Condições** | - |

### Passos

**DADO** que sou um usuário não cadastrado  
**QUANDO** eu envio uma requisição **POST** para `/api/users/register` com `name`, `email` e `password`  
**E** o campo `name` informado é: `<script>alert('xss')</script>`  
**ENTÃO** o sistema deve retornar erro **400**  
**E** não executar o script  

**Pós-Condições:** Usuário não cadastrado

---