# Casos de Teste

## 📝 Contexto

Casos de teste detalhados para validar todas as funcionalidades da API de Gestão de Gastos Domésticos.

---

## 🧪 CT01 - Registro de Usuário

| ID | **CT01** |
|:--:|----------|
| **Módulo** | Usuários |
| **Requisito** | RF01 |
| **Prioridade** | 🔴 Alta |
| **Pré-condições** | API em execução |
| **Passos** | 1. Enviar POST para `/api/users/register`<br>2. Body: `{"name": "João Silva", "email": "joao@test.com", "password": "123456"}` |
| **Resultado Esperado** | - Status code 201<br>- Retorna user e token<br>- Senha não aparece na resposta |
| **Resultado Obtido** | ✅ Aprovado |

---

## 🧪 CT02 - Login de Usuário

| ID | **CT02** |
|:--:|----------|
| **Módulo** | Usuários |
| **Requisito** | RF01 |
| **Prioridade** | 🔴 Alta |
| **Pré-condições** | Usuário cadastrado |
| **Passos** | 1. Enviar POST para `/api/users/login`<br>2. Body: `{"email": "joao@test.com", "password": "123456"}` |
| **Resultado Esperado** | - Status code 200<br>- Retorna user e token JWT válido |
| **Resultado Obtido** | ✅ Aprovado |

---

## 🧪 CT03 - Cadastrar Despesa Fixa

| ID | **CT03** |
|:--:|----------|
| **Módulo** | Despesas Fixas |
| **Requisito** | RF02 |
| **Prioridade** | 🔴 Alta |
| **Pré-condições** | Usuário autenticado |
| **Passos** | 1. Enviar POST para `/api/expenses/fixed`<br>2. Header: `Authorization: Bearer {token}`<br>3. Body: `{"name": "Aluguel", "value": 1000}` |
| **Resultado Esperado** | - Status code 201<br>- Despesa criada com status "Pendente"<br>- paidValue = 0, remainingValue = 1000 |
| **Resultado Obtido** | ✅ Aprovado |

---

## 🧪 CT04 - Cadastrar Receita

| ID | **CT04** |
|:--:|----------|
| **Módulo** | Receitas |
| **Requisito** | RF04 |
| **Prioridade** | 🔴 Alta |
| **Pré-condições** | Usuário autenticado sem receita |
| **Passos** | 1. Enviar POST para `/api/revenues`<br>2. Header: `Authorization: Bearer {token}`<br>3. Body: `{"currentValue": 5000, "previousValue": 4500}` |
| **Resultado Esperado** | - Status code 201<br>- usedValue = 0<br>- availableValue = 5000 |
| **Resultado Obtido** | ✅ Aprovado |

---

## 🧪 CT05 - Processar Pagamento

| ID | **CT05** |
|:--:|----------|
| **Módulo** | Pagamentos |
| **Requisito** | RF05 |
| **Prioridade** | 🔴 Alta |
| **Pré-condições** | Usuário com receita e despesa cadastradas |
| **Passos** | 1. Enviar POST para `/api/expenses/payment`<br>2. Header: `Authorization: Bearer {token}`<br>3. Body: `{"expenseId": "{id}", "expenseType": "fixed", "amount": 500, "description": "Pagamento parcial"}` |
| **Resultado Esperado** | - Status code 201<br>- Receita deduzida em 500<br>- Despesa paidValue aumentado em 500<br>- Status da despesa atualizado |
| **Resultado Obtido** | ✅ Aprovado |

---

## 🧪 CT06 - Listar Despesas Fixas

| ID | **CT06** |
|:--:|----------|
| **Módulo** | Despesas Fixas |
| **Requisito** | RF02 |
| **Prioridade** | 🟡 Média |
| **Pré-condições** | Despesas cadastradas |
| **Passos** | 1. Enviar GET para `/api/expenses/fixed` |
| **Resultado Esperado** | - Status code 200<br>- Retorna array de despesas |
| **Resultado Obtido** | ✅ Aprovado |

---

## 🧪 CT07 - Dashboard Visual

| ID | **CT07** |
|:--:|----------|
| **Módulo** | Dashboard |
| **Requisito** | RF07 |
| **Prioridade** | 🟡 Média |
| **Pré-condições** | API em execução |
| **Passos** | 1. Acessar `http://localhost:3000/api/dashboard` no navegador |
| **Resultado Esperado** | - Página HTML renderizada<br>- Gráficos visíveis<br>- Tabela de despesas |
| **Resultado Obtido** | ✅ Aprovado |

---

## 🧪 CT08 - Teste de Segurança - Token Inválido

| ID | **CT08** |
|:--:|----------|
| **Módulo** | Segurança |
| **Requisito** | RNF01 |
| **Prioridade** | 🔴 Alta |
| **Pré-condições** | API em execução |
| **Passos** | 1. Enviar POST para `/api/expenses/fixed` sem token |
| **Resultado Esperado** | - Status code 401<br>- Mensagem: "Token não fornecido" |
| **Resultado Obtido** | ✅ Aprovado |

---

## 📊 Resumo de Execução

| Status | Quantidade | Percentual |
|:------:|:----------:|:----------:|
| ✅ **Aprovado** | 8 | 100% |
| ❌ **Reprovado** | 0 | 0% |
| ⏸️ **Bloqueado** | 0 | 0% |
| ⏭️ **Não Executado** | 0 | 0% |

**Taxa de Sucesso**: 100%

---

## 🔗 Próximos Passos

- Ver [Histórico de Defeitos](./Histórico-de-Defeitos)
- Ver [Plano de Testes](./Plano-de-Testes)

---

[← Voltar para Home](./Home)