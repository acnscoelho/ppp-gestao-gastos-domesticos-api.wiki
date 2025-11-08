_Baseado na ISO-29119-3_

---

## 1. Épicos e Estimativa Geral de Esforço em Testes

| Épico | Esforço |
|-------|----------|
| Épico 1 - Gerenciamento de Usuários | Médio |
| Épico 2 – Gerenciamento de Despesas Fixas | Médio |
| Épico 3 – Gerenciamento de Despesas Variáveis | Médio |
| Épico 4 – Gerenciamento de Receitas | Médio |
| Épico 5 – Processamento de Pagamentos | Alto |
| Épico 6 – Consulta de Pagamentos | Médio |
| Épico 7 – Dashboard e Relatórios Financeiros | Médio |

---

## 2. User Stories e Estimativa de Esforço em Testes

### Relacionado ao: [RF01]

| Código | Descrição | Esforço |
|---------|------------|----------|
| US01 | Como usuário não cadastrado, eu quero me registrar no sistema para poder acessar as funcionalidades de gestão financeira. | Alto |
| US02 | Como usuário cadastrado, eu quero fazer login no sistema para acessar minha conta de forma segura. | Alto |
| US03 | Como usuário autenticado, eu quero visualizar meu perfil para verificar meus dados cadastrais. | Médio |
| US04 | Como usuário autenticado, eu quero atualizar meu perfil para manter meus dados atualizados. | Médio |
| US05 | Como usuário autenticado, eu quero excluir minha conta para remover permanentemente meus dados do sistema. | Baixo |

---

### Relacionado ao: [RF02]

| Código | Descrição | Esforço |
|---------|------------|----------|
| US06 | Como usuário autenticado, eu quero cadastrar uma despesa fixa para registrar despesas mensais recorrentes (ex: aluguel, internet, etc). | Alto |
| US07 | Como usuário, eu quero listar todas as despesas fixas para visualizar todas as despesas fixas cadastradas no sistema. | Alto |
| US08 | Como usuário, eu quero visualizar detalhes de uma despesa fixa para ver informações completas de uma despesa específica. | Médio |
| US09 | Como usuário autenticado, eu quero atualizar uma despesa fixa para corrigir ou modificar informações de uma despesa existente. | Médio |
| US10 | Como usuário autenticado, eu quero excluir uma despesa fixa para remover despesas que não são mais necessárias. | Baixo |

---

### Relacionado ao: [RF03]

| Código | Descrição | Esforço |
|---------|------------|----------|
| US11 | Como usuário autenticado, eu quero cadastrar uma despesa variável para registrar despesas não recorrentes ou com valores variáveis (ex: alimentação, transporte). | Alto |
| US12 | Como usuário, eu quero listar todas as despesas variáveis para visualizar todas as despesas variáveis cadastradas no sistema. | Alto |
| US13 | Como usuário, eu quero visualizar detalhes de uma despesa variável para ver informações completas de uma despesa específica. | Médio |
| US14 | Como usuário autenticado, eu quero atualizar uma despesa variável para corrigir ou modificar informações de uma despesa existente. | Médio |
| US15 | Como usuário autenticado, eu quero excluir uma despesa variável para remover despesas que não são mais necessárias. | Baixo |

---

### Relacionado ao: [RF04]

| Código | Descrição | Esforço |
|---------|------------|----------|
| US16 | Como usuário autenticado, eu quero cadastrar minha receita mensal para registrar quanto dinheiro tenho disponível para gastos. | Alto |
| US17 | Como usuário autenticado, eu quero visualizar minha receita para ver quanto tenho disponível, quanto já usei e meu histórico. | Alto |
| US18 | Como usuário autenticado, eu quero atualizar minha receita para corrigir o valor atual ou registrar nova entrada de dinheiro. | Médio |
| US19 | Como usuário autenticado, eu quero excluir minha receita para remover o registro quando não tiver mais valores utilizados. | Baixo |
| US20 | Como usuário autenticado, eu quero visualizar resumo da minha receita para ver estatísticas e informações consolidadas. | Médio |

---

### Relacionado ao: [RF05]

| Código | Descrição | Esforço |
|---------|------------|----------|
| US21 | Como usuário autenticado, eu quero registrar um pagamento para uma despesa fixa para marcar que paguei total ou parcialmente uma despesa. | Alto |
| US22 | Como usuário autenticado, eu quero registrar um pagamento para uma despesa variável para marcar que paguei total ou parcialmente uma despesa. | Alto |
| US23 | Como usuário autenticado, eu quero que o sistema deduza automaticamente o valor pago da minha receita disponível para manter controle preciso do dinheiro disponível. | Alto |
| US24 | Como usuário autenticado, eu quero que o sistema atualize o status da despesa automaticamente para saber quando uma despesa está pendente, parcialmente paga ou totalmente paga. | Alto |
| US25 | Como usuário autenticado, eu quero ser impedido de fazer pagamentos sem receita suficiente para evitar inconsistências financeiras. | Alto |

---

### Relacionado ao: [RF06]

| Código | Descrição | Esforço |
|---------|------------|----------|
| US26 | Como usuário, eu quero listar todos os pagamentos para visualizar histórico completo de pagamentos. | Médio |
| US27 | Como usuário autenticado, eu quero visualizar meus pagamentos para ver apenas os pagamentos que realizei. | Médio |
| US28 | Como usuário, eu quero visualizar pagamentos de uma despesa específica para ver histórico de pagamentos de uma despesa. | Médio |
| US29 | Como usuário, eu quero visualizar resumo de pagamentos para ver estatísticas como total pago, média de pagamentos, etc. | Baixo |
| US30 | Como usuário autenticado, eu quero excluir um pagamento para corrigir erros de lançamento. | Baixo |

---

### Relacionado ao: [RF07]

| Código | Descrição | Esforço |
|---------|------------|----------|
| US31 | Como usuário, eu quero visualizar um dashboard visual para ter uma visão geral das minhas finanças com gráficos e tabelas. | Médio |
| US32 | Como usuário, eu quero visualizar resumo financeiro completo para ver totais de despesas fixas, variáveis, receitas e situação final. | Alto |
| US33 | Como usuário, eu quero visualizar despesas por tipo para filtrar e ver apenas despesas fixas ou apenas variáveis. | Médio |
| US34 | Como usuário, eu quero obter dados do dashboard via API para integrar com outras aplicações ou fazer atualizações dinâmicas. | Baixo |

---

## 3. Condições de Teste e Camadas

| ID | Condição | Resultado Esperado | Camada |
|----|-----------|--------------------|---------|
| US01 | Cadastrar usuário no sistema | Usuário cadastrado com sucesso | API |
| US02 | Fazer login no sistema | Login realizado com sucesso | API |
| US03 | Visualizar perfil do usuário | Dados cadastrais exibidos corretamente | API |
| US04 | Atualizar dados do perfil do usuário | Dados do perfil atualizados com sucesso | API |
| US05 | Excluir conta do usuário | Conta excluída permanentemente do sistema | API |
| US06 | Cadastrar despesa fixa | Despesa fixa registrada com sucesso | API |
| US07 | Listar todas as despesas fixas | Todas as despesas fixas cadastradas exibidas corretamente | API |
| US08 | Visualizar detalhes de uma despesa fixa | Detalhes completos da despesa fixa exibidos corretamente | API |
| US09 | Atualizar uma despesa fixa | Informações da despesa fixa atualizadas com sucesso | API |
| US10 | Excluir despesa fixa | Despesa fixa removida com sucesso | API |
| US11 | Cadastrar despesa variável | Despesa variável registrada com sucesso | API |
| US12 | Listar todas as despesas variáveis | Todas as despesas variáveis cadastradas exibidas corretamente | API |
| US13 | Visualizar detalhes de uma despesa variável | Detalhes completos da despesa variável exibidos corretamente | API |
| US14 | Atualizar uma despesa variável | Informações da despesa variável atualizadas com sucesso | API |
| US15 | Excluir despesa variável | Despesa variável removida com sucesso | API |
| US16 | Cadastrar receita | Receita registrada com sucesso | API |
| US17 | Visualizar receita | Informações de receita exibidas corretamente | API |
| US18 | Atualizar receita | Receita atualizada com sucesso | API |
| US19 | Excluir receita | Receita removida com sucesso | API |
| US20 | Visualizar resumo da receita | Resumo da receita exibido corretamente | API |
| US21 | Registrar pagamento de despesa fixa | Pagamento de despesa fixa registrado corretamente | API |
| US22 | Registrar pagamento de despesa variável | Pagamento de despesa variável registrado corretamente | API |
| US23 | Deduzir valor pago da receita disponível | Receita atualizada corretamente após dedução do pagamento | API |
| US24 | Atualizar status da despesa automaticamente | Status da despesa atualizado corretamente | API |
| US25 | Impedir pagamento sem receita suficiente | Pagamento bloqueado por falta de receita suficiente | API |
| US26 | Listar histórico de pagamentos | Histórico completo de pagamentos exibido corretamente | API |
| US27 | Visualizar pagamentos realizados pelo usuário | Pagamentos do usuário exibidos corretamente | API |
| US28 | Visualizar pagamentos de uma despesa específica | Histórico de pagamentos da despesa exibido corretamente | API |
| US29 | Visualizar resumo de pagamentos | Estatísticas e médias de pagamentos exibidas corretamente | API |
| US30 | Excluir pagamento com erro de lançamento | Pagamento excluído com sucesso | API |
| US31 | Visualizar dashboard financeiro | Dashboard exibido com gráficos e tabelas corretamente | API |
| US32 | Visualizar resumo financeiro completo | Totais de despesas e receitas exibidos corretamente | API |
| US33 | Visualizar despesas por tipo | Despesas filtradas por tipo exibidas corretamente | API |
| US34 | Obter dados do dashboard via API | Dados retornados corretamente para integração com outras aplicações | API |

---

## 4. Missões de Teste Exploratório

Test Charter 1
- **Explore** a API de Despesas fixas  
  **Com** a heurística **VADER - Verbs**  
  **Descobrir** se métodos HTTP não permitidos retornam erros apropriados.

Test Charter 2
- **Explore** endpoints protegidos da API  
  **Com** a heurística **VADER - Authorization/Authentication**  
  **Descobrir** se tokens inválidos ou ausentes são tratados corretamente.

Test Charter 3
- **Explore** a API de cadastro de usuários  
  **Com** a heurística **VADER - Data**  
  **Descobrir** como a API lida com diferentes tipos e formatos de dados.

Test Charter 4
- **Explore** cenários de falha na API  
  **Com** a heurística **VADER - Errors**  
  **Descobrir** se tokens inválidos ou ausentes são tratados corretamente.

Test Charter 5
- **Explore** a performance da API  
  **Com** a heurística **VADER - Responsiveness**  
  **Descobrir** se os tempos de resposta estão dentro do esperado.

---

## 5. Testes Não-Funcionais

| Tipo | Teste | Resultado Esperado |
|-------|--------|--------------------|
| Segurança | O sistema deve usar tokens JWT para autenticação com expiração configurável | O sistema autentica usuários por meio de tokens JWT válidos e rejeita tokens expirados ou inválidos. |
| Performance | As requisições devem ser processadas em menos de 6 segundos | O tempo médio de resposta das requisições permanece abaixo de 6 segundos sob carga normal. |
| Performance | O sistema deve suportar até 50 usuários realizando 500 requisições simultâneas | O sistema mantém estabilidade e respostas corretas durante 500 requisições simultâneas, sem falhas ou degradação significativa. |
| Usabilidade | O sistema deve retornar mensagens de erro claras e descritivas em português | As mensagens de erro apresentadas estão em português, são compreensíveis e indicam claramente a causa do problema. |
| Usabilidade | A API deve ter documentação interativa via Swagger | A documentação Swagger está acessível, atualizada e permite interação direta com os endpoints. |
| Confiabilidade | O sistema deve tratar todos os erros de forma adequada | O sistema captura e trata todas as exceções sem interrupção dos serviços, retornando respostas padronizadas e seguras. |

---

## 6. Automação de Testes

| ID | Condição | Resultado Esperado | Camada |
|----|-----------|--------------------|---------|
| US01 |Cadastrar usuário no sistema  | Usuário cadastrado com sucesso | API |
| US02 |Fazer login no sistema  | Login realizado com sucesso | API |
| US05 |Excluir conta do usuário  | Conta excluída permanentemente do sistema | API |
| US06 |Cadastrar despesa fixa  | Despesa fixa registrada com sucesso | API |
| US07 |Listar todas as despesas fixas  | Todas as despesas fixas cadastradas exibidas corretamente | API |
| US11 |Cadastrar despesa variável  | Despesa variável registrada com sucesso | API |
| US12 |Listar todas as despesas variáveis  | Todas as despesas variáveis cadastradas exibidas corretamente | API |
| US16 |Cadastrar receita  | Receita registrada com sucesso | API |
| US17 |Visualizar receita  | Informações de receita exibidas corretamente | API |
| US21 e US22 |Registrar Pagamento  | Pagamento de despesas registradas com sucesso | API |
| US26 |Listar histórico de pagamentos  | Histórico completo de pagamentos exibido corretamente | API |
---

## 7. Mapeamento dos Dados de Teste

| Dado | Tipo | Responsável | Status |
|-------|------|--------------|---------|
| Login com senha válidos  | Configuração (Para Teste de Performance) | Ana Cláudia Coelho | Done |

---

## 8. Defeitos Conhecidos

| ID | Defeito | Camada |
|----|----------|---------|
| Improvement 001 | Atualizar as rotas dos endpoints e criar rotas que não foram desenvolvidas  | API/Swagger |