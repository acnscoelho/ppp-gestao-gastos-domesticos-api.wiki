# Plano de Testes

## 📝 Objetivo

Este documento descreve a estratégia de testes para a API de Gestão de Gastos Domésticos, incluindo escopo, abordagem, recursos e cronograma.

---

## 🎯 Escopo de Testes

### Funcionalidades Incluídas

- ✅ Gerenciamento de Usuários (RF01)
- ✅ Gerenciamento de Despesas Fixas (RF02)
- ✅ Gerenciamento de Despesas Variáveis (RF03)
- ✅ Gerenciamento de Receitas (RF04)
- ✅ Processamento de Pagamentos (RF05)
- ✅ Consulta de Pagamentos (RF06)
- ✅ Dashboard e Relatórios (RF07)

### Funcionalidades Não Incluídas

- ❌ Testes de carga extrema (> 10.000 requisições)
- ❌ Testes de penetração avançados
- ❌ Testes de integração com sistemas externos

---

## 🧪 Tipos de Testes

| Tipo de Teste | Descrição | Responsável | Prioridade |
|:-------------:|-----------|-------------|:----------:|
| **Testes Funcionais** | Validar funcionalidades conforme requisitos | QA | 🔴 Alta |
| **Testes de API** | Validar endpoints, status codes, payloads | QA | 🔴 Alta |
| **Testes de Integração** | Validar fluxos completos entre módulos | QA | 🔴 Alta |
| **Testes de Segurança** | Validar autenticação, autorização, criptografia | QA | 🔴 Alta |
| **Testes de Validação** | Validar regras de negócio e validações | QA | 🟡 Média |
| **Testes de Performance** | Validar tempo de resposta e capacidade | QA | 🟡 Média |
| **Testes de Usabilidade** | Validar mensagens de erro e documentação | QA | 🟢 Baixa |

---

## 📋 Abordagem de Testes

### Testes Manuais
- Exploração de funcionalidades
- Validação de requisitos
- Testes de usabilidade

### Testes Automatizados (Futuro)
- Testes de API com Postman/Newman
- Testes unitários com Jest
- Testes de integração

### Ferramentas Utilizadas
- **Postman** - Testes de API
- **Swagger UI** - Documentação e testes interativos
- **Thunder Client / Insomnia** - Alternativas para testes
- **Navegador** - Testes do Dashboard

---

## 🎯 Critérios de Entrada

- ✅ Requisitos definidos e aprovados
- ✅ Ambiente de testes configurado
- ✅ API em execução e acessível
- ✅ Swagger documentado

## 🎯 Critérios de Saída

- ✅ 100% dos casos de teste executados
- ✅ 0 bugs críticos abertos
- ✅ Taxa de sucesso > 95%
- ✅ Documentação de defeitos completa

---

## 🐛 Gerenciamento de Defeitos

### Severidade dos Defeitos

| Severidade | Descrição | Exemplo |
|:----------:|-----------|---------|
| **Crítica** | Sistema não funciona | API não inicia |
| **Alta** | Funcionalidade principal quebrada | Login não funciona |
| **Média** | Funcionalidade secundária com problema | Erro ao atualizar perfil |
| **Baixa** | Problema cosmético ou mensagem | Erro de digitação |

### Fluxo de Defeitos

1. **Identificação** → Defeito encontrado durante testes
2. **Registro** → Defeito documentado no [Histórico de Defeitos](./Histórico-de-Defeitos)
3. **Análise** → Desenvolvedor analisa causa raiz
4. **Correção** → Desenvolvedor implementa fix
5. **Reteste** → QA valida correção
6. **Fechamento** → Defeito marcado como resolvido

---

## 📊 Métricas de Qualidade

- **Cobertura de Testes**: % de requisitos testados
- **Taxa de Sucesso**: % de casos de teste aprovados
- **Densidade de Defeitos**: Defeitos encontrados / Funcionalidade
- **Tempo de Resposta**: Tempo médio de execução das requisições

---

## 🔗 Próximos Passos

- Ver [Casos de Teste](./Casos-de-Teste)
- Ver [Histórico de Defeitos](./Histórico-de-Defeitos)

---

[← Voltar para Home](./Home)