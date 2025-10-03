## US-003 — Pedido: Criar pedido e reservar estoque

Resumo
------
Implementar a criação de pedido (`order-service`) que valida items, persiste o pedido e realiza reserva de estoque (sync call para `inventory-service` ou via evento).

BDD (Cenários)
--------------
Scenario: Criar pedido com sucesso
  Given que os itens possuem estoque disponível
  When eu chamar POST `/api/v1/orders` com customerId e items
  Then o pedido será criado com status CREATED e estoque será reservado

Scenario: Criar pedido sem estoque suficiente
  Given que não há estoque suficiente para um item
  When eu chamar POST `/api/v1/orders` com esse item
  Then o pedido retornará 400 com mensagem de erro clara

Critérios de Aceite
-------------------
- Endpoint: POST /api/v1/orders
- Persistência do pedido em Postgres
- Reserva de estoque executada e validada
- Testes unitários e pelo menos 1 teste de integração E2E (compose ou Testcontainers)

Definition of Ready
-------------------
- Esquema de Order e payload definido
- Inventory service expõe endpoint de reserva

Definition of Done
------------------
- Pedido persiste e reserva estoque com sucesso
- Tratamento de erros e casos de rollback (liberação de reserva em falhas)
- Documentação e testes existentes
