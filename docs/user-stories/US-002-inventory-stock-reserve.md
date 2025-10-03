## US-002 — Inventory: Consulta de estoque e reserva

Resumo
------
Implementar endpoints em `inventory-service` para consultar estoque por produto/sku e reservar estoque para um pedido.

BDD (Cenários)
--------------
Scenario: Consultar estoque
  Given que existe stock para um produto em um local
  When eu chamar GET `/api/v1/inventory/stock?productId={id}`
  Then retornará as quantidades disponíveis e reservadas

Scenario: Reservar estoque
  Given que existe quantidade suficiente disponível
  When eu chamar POST `/api/v1/inventory/reserve` com productId, sku, locationId e quantity
  Then a quantidade disponível será reduzida e quantityReserved será incrementado; retorno 200

Critérios de Aceite
-------------------
- Endpoints: GET /api/v1/inventory/stock, POST /api/v1/inventory/reserve, POST /api/v1/inventory/release
- Transação: evitar oversell em reservas concorrentes (DB constraint ou lock)
- Testes unitários das regras de reserva

Definition of Ready
-------------------
- Modelagem de Stock definida
- Migrations para tabela de stock

Definition of Done
------------------
- Endpoints implementados, testados e documentados
- Regras de concorrência validadas com testes
