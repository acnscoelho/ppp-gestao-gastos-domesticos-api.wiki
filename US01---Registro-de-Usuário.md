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

## Evidências de Execução — US01 Registro de Usuário

| **ID do Caso** | **Data** | **Versão / Sprint** | **Ambiente** | **Resultado** | **Evidência** |
|----------------|-----------|---------------------|---------------|----------------|----------------|
| 1.1 | 31/10/2025 | Sprint 5 | Swagger| ✅ Sucesso | ![Print sucesso](https://github.com/acnscoelho/ppp-gestao-gastos-domesticos-api/blob/main/docs/evidencias/US01_Registro_de_Usuario/us01_registro_de_usu%C3%A1rio_sucesso.jpg?raw=true) |
| 1.2 | 31/10/2025 | Sprint 5 | Swagger| ✅ Sucesso | ![Print sucesso](https://github.com/acnscoelho/ppp-gestao-gastos-domesticos-api/blob/main/docs/evidencias/US01_Registro_de_Usuario/us01_registro_de_usuario_email_ja_cadastrado.jpg?raw=true) |
| 1.3 | 31/10/2025 | Sprint 5 | Swagger| ✅ Sucesso | ![Print sucesso](https://github.com/acnscoelho/ppp-gestao-gastos-domesticos-api/blob/main/docs/evidencias/US01_Registro_de_Usuario/us01_registro_de_usuario_com_campos_obrigatorios_ausentes.jpg?raw=true) |
| 1.4 | 31/10/2025 | Sprint 5 | Swagger| ✅ Sucesso | ![Print sucesso](https://github.com/acnscoelho/ppp-gestao-gastos-domesticos-api/blob/main/docs/evidencias/US01_Registro_de_Usuario/us01_registro_de_usuario_com_senha_menor_que_6_caracteres.jpg?raw=true) |
| 1.5 | 31/10/2025 | Sprint 5 | Swagger| ❌ Falha | ![Erro email duplicado](https://github.com/acnscoelho/ppp-gestao-gastos-domesticos-api/blob/main/docs/evidencias/US01_Registro_de_Usuario/injecao_de_codigo.jpg?raw=true) |

---