**Data e Hora do Início:** 03 de novembro de 2025  
**Nome do Testador:** Ana Cláudia Coelho  
**Módulo:** Cenários de falha na API  

---

### 🎯 Test Charter
Explore cenários de falha na API  
Com a heurística **VADER – Errors**  
Para descobrir se tokens inválidos ou ausentes são tratados corretamente.

**Tamanho da Sessão:** 10 minutos  

---

### 🧩 Notas
- (I) Importei o json do Swagger no Postman para realizar os testes  
- (I) Testei com verbos diferentes nos endpoints, verificando os campos obrigatórios e o comportamento da API  

> (*) Podem ser (I)nformações ou (R)iscos.

---

### 🐞 Defeitos
- Ao informar um verbo que não é utilizado para esse endpoint, o erro retornado é **404** com a mensagem *“Endpoint não encontrado”*, quando deveria retornar **405** com a mensagem *“Method Not Allowed”*.

---

### ❓ Perguntas
1. As mensagens devem ser padronizadas para todos os endpoints?  
2. Quem decide quais são as mensagens corretas para serem consideradas como padrões?
