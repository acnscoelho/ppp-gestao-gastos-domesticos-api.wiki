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

---

## 🧾 Evidências de Execução

| **Data** | **Versão / Sprint** | **Ambiente** | **Resultado** | **Evidência** |
|-----------|---------------------|---------------|----------------|----------------|
| dd/mm/aaaa | Sprint X | Homologação | ✅ Sucesso | ![Descrição do print](link_ou_upload_da_imagem) |
| dd/mm/aaaa | Sprint X | Homologação | ❌ Falha | ![Descrição do erro](link_ou_upload_da_imagem) |

### 🔍 Observações
- **Resumo da execução:** (ex: Teste executado com sucesso, usuário criado corretamente)
- **Status HTTP esperado:** (ex: 201 Created)
- **Status HTTP retornado:** (ex: 201 Created)
- **Logs relevantes:**  
  ```
  Exemplo de resposta da API ou mensagem de erro
  ```
- **Responsável pela execução:** Nome do QA  
- **Data da execução:** dd/mm/aaaa  

---

## 📎 Evidências complementares (opcional)

- **Prints de tela:**  
  - ![Print 1](link_ou_upload_da_imagem)  
  - ![Print 2](link_ou_upload_da_imagem)

- **Vídeo curto da execução (opcional):**  
  [Link para o vídeo de evidência](link_ou_upload_do_video)

---

### ✅ Status Final
**Conclusão:** (Aprovado / Reprovado / Em análise)  
**Observação final:** (ex: Teste reexecutado após correção e validado com sucesso)

---

