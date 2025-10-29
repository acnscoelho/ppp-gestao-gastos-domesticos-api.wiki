# Requisitos Não Funcionais

## 📝 Contexto

Os Requisitos Não Funcionais (RNF) definem as características de qualidade do sistema, como performance, segurança, usabilidade e manutenibilidade.

---

## 🎯 Requisitos Identificados

| ID | Categoria | Requisito Não Funcional | Descrição | Prioridade |
|:--:|-----------|-------------------------|-----------|:----------:|
| **RNF01** | **Segurança** | Autenticação JWT | O sistema deve usar tokens JWT para autenticação com expiração configurável | 🔴 Alta |
| **RNF02** | **Segurança** | Criptografia de Senhas | As senhas devem ser criptografadas usando bcrypt antes de serem armazenadas | 🔴 Alta |
| **RNF03** | **Segurança** | Proteção de Rotas | Rotas sensíveis devem exigir autenticação válida | 🔴 Alta |
| **RNF04** | **Performance** | Tempo de Resposta | As requisições devem ser processadas em menos de 500ms | 🟡 Média |
| **RNF05** | **Performance** | Capacidade | O sistema deve suportar até 1000 requisições simultâneas | 🟡 Média |
| **RNF06** | **Usabilidade** | Mensagens de Erro | O sistema deve retornar mensagens de erro claras e descritivas em português | 🔴 Alta |
| **RNF07** | **Usabilidade** | Documentação | A API deve ter documentação interativa via Swagger | 🔴 Alta |
| **RNF08** | **Confiabilidade** | Validação de Dados | Todos os dados de entrada devem ser validados | 🔴 Alta |
| **RNF09** | **Confiabilidade** | Tratamento de Erros | O sistema deve tratar todos os erros de forma adequada | 🔴 Alta |
| **RNF10** | **Manutenibilidade** | Código Limpo | O código deve seguir padrões de Clean Code | 🟡 Média |
| **RNF11** | **Manutenibilidade** | Arquitetura MVC | O sistema deve seguir o padrão MVC (Model-View-Controller) | 🟡 Média |
| **RNF12** | **Compatibilidade** | Cross-Platform | A API deve funcionar em Windows, Linux e macOS | 🟡 Média |

---

## 📊 Distribuição por Categoria

- **Segurança**: 3 requisitos
- **Performance**: 2 requisitos
- **Usabilidade**: 2 requisitos
- **Confiabilidade**: 2 requisitos
- **Manutenibilidade**: 2 requisitos
- **Compatibilidade**: 1 requisito

---

## 🔒 Detalhamento - Segurança

### RNF01 - Autenticação JWT
- Uso de jsonwebtoken
- Token válido por 24 horas
- Validação em middleware authenticateToken

### RNF02 - Criptografia de Senhas
- Algoritmo bcrypt com salt rounds = 10
- Apenas hash é armazenado

### RNF03 - Proteção de Rotas
- **Rotas Públicas**: /register, /login, /health
- **Rotas Protegidas**: Criação, atualização e exclusão

---

## ⚡ Detalhamento - Performance

### RNF04 - Tempo de Resposta
- Alvo: < 500ms para 95% das requisições
- Logs de tempo de resposta

### RNF05 - Capacidade
- Suporte a 1000 requisições simultâneas
- Arquitetura escalável

---

## 🔗 Próximos Passos

- Ver [Requisitos Funcionais](./Requisitos-Funcionais)
- Ver [Plano de Testes](./Plano-de-Testes)

---

[← Voltar para Requisitos](./Requisitos) | [← Voltar para Home](./Home)