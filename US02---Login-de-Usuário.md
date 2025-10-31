## ID: 1.2
### Título: Login de Usuário
**Rastreabilidade:** US02  
**Pré-Condições:** Usuário cadastrado no sistema

---

### Passos

| Critério | Descrição |
|-----------|------------|
| **CA02.1** | **DADO** que sou um usuário cadastrado<br>**QUANDO** eu envio uma requisição POST para `/api/users/login` com `email` e `password` corretos<br>**ENTÃO** o sistema deve autenticar minha conta e retornar meus dados com token JWT |
| **CA02.2** | **DADO** que sou um usuário cadastrado<br>**QUANDO** eu tento fazer login com senha incorreta<br>**ENTÃO** o sistema deve retornar erro **401** com mensagem `"Credenciais inválidas"` |
| **CA02.3** | **DADO** que não sou cadastrado<br>**QUANDO** eu tento fazer login com email não existente<br>**ENTÃO** o sistema deve retornar erro **401** com mensagem `"Credenciais inválidas"` |

---

### Pós-Condições
Usuário autenticado com sucesso e token JWT gerado.

---

## ID: 1.3
### Título: Visualizar Perfil
**Rastreabilidade:** US03  
**Pré-Condições:** Usuário autenticado

---

### Passos

| Critério | Descrição |
|-----------|------------|
| **CA03.1** | **DADO** que sou um usuário autenticado<br>**QUANDO** eu envio uma requisição GET para `/api/users/profile` com token válido<br>**ENTÃO** o sistema deve retornar meus dados completos (sem senha) |
| **CA03.2** | **DADO** que não estou autenticado<br>**QUANDO** eu tento acessar o perfil sem token<br>**ENTÃO** o sistema deve retornar erro **401** com mensagem `"Token não fornecido"` |
| **CA03.3** | **DADO** que estou autenticado<br>**QUANDO** eu envio um token inválido ou expirado<br>**ENTÃO** o sistema deve retornar erro **401** com mensagem `"Token inválido"` |

---

### Pós-Condições
Perfil visualizado com sucesso.

---

## ID: 1.4
### Título: Atualizar Perfil
**Rastreabilidade:** US04  
**Pré-Condições:** Usuário autenticado e token válido

---

### Passos

| Critério | Descrição |
|-----------|------------|
| **CA04.1** | **DADO** que sou um usuário autenticado<br>**QUANDO** eu envio uma requisição PUT para `/api/users/profile` com novos dados válidos<br>**ENTÃO** o sistema deve atualizar meus dados e retornar as informações atualizadas |
| **CA04.2** | **DADO** que sou um usuário autenticado<br>**QUANDO** eu tento atualizar meu email para um já existente<br>**ENTÃO** o sistema deve retornar erro **400** com mensagem `"Email já está em uso"` |

---

### Pós-Condições
Dados do perfil atualizados com sucesso.

---

## ID: 1.5
### Título: Excluir Conta
**Rastreabilidade:** US05  
**Pré-Condições:** Usuário autenticado e token válido

---

### Passos

| Critério | Descrição |
|-----------|------------|
| **CA05.1** | **DADO** que sou um usuário autenticado<br>**QUANDO** eu envio uma requisição DELETE para `/api/users/profile`<br>**ENTÃO** o sistema deve excluir minha conta e todos os dados relacionados |

---

### Pós-Condições
Conta do usuário removida com sucesso.

---
