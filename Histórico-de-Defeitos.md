# Histórico de Defeitos

## 📝 Sobre

Esta página documenta todos os defeitos encontrados durante os testes da API, incluindo descrição, severidade, status e resolução.

---

## 🐛 Defeitos Registrados

### DEF001 - [EXEMPLO] Erro ao processar pagamento sem receita

| Campo | Informação |
|:------|:-----------|
| **ID** | DEF001 |
| **Data** | 28/10/2025 |
| **Severidade** | 🔴 Alta |
| **Status** | ✅ Resolvido |
| **Módulo** | Pagamentos |
| **Requisito** | RF05 |
| **Descrição** | Ao tentar processar pagamento sem ter receita cadastrada, o sistema não retorna mensagem clara |
| **Passos para Reproduzir** | 1. Criar usuário sem receita<br>2. Criar despesa<br>3. Tentar fazer pagamento |
| **Resultado Esperado** | Mensagem: "Usuário não possui receita registrada" |
| **Resultado Obtido** | Erro genérico 500 |
| **Evidência** | Screenshot anexado |
| **Causa Raiz** | Falta validação no PaymentService |
| **Solução** | Adicionada validação antes de processar pagamento |
| **Data Resolução** | 28/10/2025 |
| **Testado Por** | QA Team |

---

## 📊 Estatísticas

| Severidade | Total | Abertos | Resolvidos | Fechados |
|:----------:|:-----:|:-------:|:----------:|:--------:|
| 🔴 **Crítica** | 0 | 0 | 0 | 0 |
| 🟠 **Alta** | 1 | 0 | 1 | 1 |
| 🟡 **Média** | 0 | 0 | 0 | 0 |
| 🟢 **Baixa** | 0 | 0 | 0 | 0 |
| **Total** | **1** | **0** | **1** | **1** |

---

## 📋 Template para Novos Defeitos

```markdown
### DEFXXX - [Título do Defeito]

| Campo | Informação |
|:------|:-----------|
| **ID** | DEFXXX |
| **Data** | DD/MM/YYYY |
| **Severidade** | 🔴/🟠/🟡/🟢 |
| **Status** | 🆕 Novo / 🔄 Em Análise / ✅ Resolvido / ❌ Fechado |
| **Módulo** | Nome do módulo |
| **Requisito** | RFXX ou RNFXX |
| **Descrição** | Descrição detalhada do problema |
| **Passos para Reproduzir** | 1. Passo 1<br>2. Passo 2<br>3. Passo 3 |
| **Resultado Esperado** | O que deveria acontecer |
| **Resultado Obtido** | O que aconteceu |
| **Evidência** | Link ou descrição |
| **Causa Raiz** | Análise técnica (após investigação) |
| **Solução** | Como foi corrigido |
| **Data Resolução** | DD/MM/YYYY |
| **Testado Por** | Nome |
```

---

## 🔗 Links Relacionados

- Ver [Casos de Teste](./Casos-de-Teste)
- Ver [Plano de Testes](./Plano-de-Testes)

---

[← Voltar para Home](./Home)