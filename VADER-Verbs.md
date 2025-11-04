# Relatório de Sessão – VADER: Verbs

**Data e Hora do Início:** 03 de novembro de 2025  
**Nome do Testador:** Ana Cláudia Coelho  
**Módulo:** Despesas  

---

### 🎯 Test Charter
Explore a API de Despesas fixas  
Com a heurística **VADER - Verbs**  
Para descobrir se métodos HTTP não permitidos retornam erros apropriados.

**Tamanho da Sessão:** 10 minutos  

---

### 🧩 Notas
- (I) Importei o json do Swagger no Postman para realizar os testes  
- (I) Não funcionou nos verbos: PUT, DELETE e PATCH, mas o retorno foi **404 (Not Found)** em vez de **405 (Method Not Allowed)**  

> (*) Podem ser (I)nformações ou (R)iscos.

---

### 🐞 Defeitos
- Foi possível visualizar os dados da despesa cadastrada com o **GET** no endpoint onde só havia **POST**

---

### ❓ Perguntas
- Deveria ser possível visualizar os dados da consulta com o **GET** mesmo não estando documentado no Swagger?
