**Data e Hora do Início:** 03 de novembro de 2025  
**Nome do Testador:** Ana Cláudia Coelho  
**Módulo:** Profile  

---

### 🎯 Test Charter
Explore endpoints protegidos da API  
Com a heurística **VADER - Authorization/Authentication**  
Para descobrir se tokens inválidos ou ausentes são tratados corretamente.

**Tamanho da Sessão:** 10 minutos  

---

### 🧩 Notas
- (I) Importei o json do Swagger no Postman para realizar os testes  
- (I) Testei informando o token inválido  
- (I) Testei sem informar o token  

> (*) Podem ser (I)nformações ou (R)iscos.

---

### 🐞 Defeitos
- Quando informo o token inválido, o caso de teste informa que deverá retornar erro **401** com a mensagem *“Token inválido”*; no Swagger e no Postman informam que deverá retornar o erro **403** com a mensagem *“Token inválido ou expirado”*  
- Quando não informo o token, o caso de teste informa que deverá retornar erro **401** com a mensagem *“Token não fornecido”*; no Swagger informa que deverá retornar o erro **401** com a mensagem *“Token de acesso requerido”* e no Postman informa que deverá retornar o erro **403** com a mensagem *“Token inválido ou expirado”*

---

### ❓ Perguntas
- Em qual dos três tem o retorno e a mensagem correta?
