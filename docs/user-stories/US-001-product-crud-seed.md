## US-001 — Produto: CRUD básico e seed de dados

Resumo
------
Implementar CRUD de produtos no `product-service` com endpoints OpenAPI e seed de dados para demo.

BDD (Cenários)
--------------
Scenario: Criar produto
  Given que o serviço de produtos está em execução
  When eu enviar POST `/api/v1/products` com payload válido
  Then o produto será criado e retornará 201 com o objeto criado

Scenario: Listar produtos
  Given que existem produtos seed
  When eu chamar GET `/api/v1/products`
  Then será retornada uma lista paginada com os produtos

Critérios de Aceite
-------------------
- Endpoints: POST /api/v1/products, GET /api/v1/products, GET /api/v1/products/{id}, PUT /api/v1/products/{id}
- OpenAPI disponível em `/openapi.yaml`
- Seed de ao menos 5 produtos disponíveis via script ou migration
- Testes unitários cobrindo serviços e controllers

Definition of Ready
-------------------
- Modelagem de entidade `Product` definida
- Esquema de DB e ferramenta de migrations escolhida (Flyway/Liquibase)

Definition of Done
------------------
- Endpoints implementados e documentados
- Migration e seed criados
- Testes unitários passando
- Postgres schema aplicado via compose
