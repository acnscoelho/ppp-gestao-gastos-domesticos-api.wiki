**Data e Hora do Início:** 03 de novembro de 2025  
**Nome do Testador:** Ana Cláudia Coelho  
**Módulo:** Login  

---

### 🎯 Test Charter
Explore a performance da API  
Com a heurística **VADER - Responsiveness**  
Para descobrir se os tempos de resposta estão dentro do esperado.

**Tamanho da Sessão:** 10 minutos  

---

### 🧩 Notas
- (I) Importei o json do Swagger no Postman para realizar os testes  
- (I) No Postman fiz um teste de performance com 5 usuários enviando requisições de login a cada um minuto  
- (I) Foram 179 requisições sem taxa de erros, o P90 de 657ms e P95 de 774ms  

> (*) Podem ser (I)nformações ou (R)iscos.

---

### 🐞 Defeitos
- Quando fiz o mesmo teste com 10 usuários enviando requisições de login a cada minuto, a taxa de erro chegou a **100%**

---

### ❓ Perguntas
- Essa API está preparada para ter acesso de mais de 10 usuários por minuto?
