# Entidades de Domínio e Plano de Microserviços

Objetivo
--------

Definir as entidades de domínio centrais para o sistema de vendas e controle de estoque e propor uma decomposição em microserviços com um plano de implementação prático, considerando que o projeto começará com um único desenvolvedor.

Resumo executivo
----------------

O domínio principal agrupa operações de catálogo (produtos), inventário, pedidos/vendas, clientes, pagamentos e relatórios. Para minimizar complexidade inicial e acelerar desenvolvimento por um desenvolvedor solo, recomenda-se começar com 2-3 serviços bem delimitados (Product, Inventory e Order) e manter Auth e Frontend como módulos auxiliares ou stubs. A decomposição futura pode crescer conforme a equipe aumentar.

Entidades de domínio (descrição e atributos principais)
-----------------------------------------------------

1. Product (Produto)
   - ID: UUID
   - SKU: string (único por variante)
   - name: string
   - description: string
   - price: decimal
   - attributes: map (tamanho, cor, etc.)
   - images: list(url)
   - categories: list(UUID)
   - createdAt, updatedAt

2. Category (Categoria)
   - ID: UUID
   - name: string
   - parentId: UUID (nullable)

3. InventoryLocation (Local/Depósito)
   - ID: UUID
   - name: string
   - address/metadados

4. Stock (Estoque por SKU e Local)
   - id: composite (productId, sku, locationId)
   - quantityAvailable: int
   - quantityReserved: int
   - safetyStock: int
   - lastMovementAt

5. Customer (Cliente)
   - ID: UUID
   - name: string
   - email: string
   - phone
   - addresses: list(address)

6. Order (Pedido)
   - ID: UUID
   - customerId: UUID
   - items: list({productId, sku, quantity, priceAtOrder})
   - totalAmount: decimal
   - status: enum (CREATED, RESERVED, PAID, SHIPPED, CANCELLED)
   - payments: list(paymentId)
   - createdAt, updatedAt

7. Payment (Pagamento)
   - ID: UUID
   - orderId: UUID
   - method: enum (CARD, PIX, BOLETO, CASH)
   - status: enum (PENDING, AUTHORIZED, CAPTURED, FAILED)
   - providerReference

8. StockMovement (Movimentação de Estoque)
   - ID: UUID
   - productId, sku, locationId
   - delta: int (positivo para entrada, negativo para saída)
   - reason: enum (SALE, RESTOCK, ADJUSTMENT, TRANSFER)
   - relatedOrderId (nullable)
   - createdAt

9. Audit / Events
   - Modelar eventos de domínio que serão publicados: ProductCreated/Updated, StockReserved, StockReleased, OrderCreated, OrderPaid, OrderCancelled.

Modelo conceitual e boundaries
------------------------------

- Bounded Contexts sugeridos:
  - Catalog (Product, Category)
  - Inventory (InventoryLocation, Stock, StockMovement)
  - Order (Order, Payment, Customer - leve)
  - Billing (futuro: faturas, notas fiscais)
  - Auth (autenticação/identidade)

Possíveis microserviços e responsabilidades
------------------------------------------

Para um time pequeno (ou desenvolvedor solo) é importante balancear coesão e simplicidade. Abaixo, uma decomposição prática.

1. product-service (Catalog)
   - Responsabilidades: CRUD de produtos, categorias, pesquisa básica, expose OpenAPI.
   - Persistência: PostgreSQL (schema product)
   - Eventos: publica ProductCreated/ProductUpdated
   - Tecnologias: Java 25 + Spring Boot/Quarkus, Flyway, Testcontainers para testes.

2. inventory-service (Inventory)
   - Responsabilidades: gerenciar locais, quantidades, reserva e liberação de estoque, reconciliations.
   - Persistência: PostgreSQL (schema inventory)
   - Eventos: publica StockReserved/StockReleased/StockAdjusted
   - Observações: lógica crítica para concorrência e transações.

3. order-service (Orders)
   - Responsabilidades: criar pedidos, orquestrar reservas de estoque (via eventos), status do pedido, integração com payment-service (ou mock).
   - Persistência: PostgreSQL (schema order)
   - Eventos: publica OrderCreated, OrderPaid, OrderCancelled

4. payment-service (opcional inicialmente)
   - Responsabilidades: integrar com gateways de pagamento, normalizar callbacks.
   - Inicialmente: mock/in-process no order-service para reduzir overhead.

5. auth-service (externo ou gerenciado)
   - Responsabilidade: autenticação/authorization. Recomenda-se usar Keycloak ou Spring Authorization Server; para MVP, usar um mock com tokens simples.

6. gateway / api-gateway (opcional)
   - Responsabilidade: roteamento, TLS, rate-limiting. Para MVP usar reverse proxy simples (NGINX) ou expor serviços diretamente em portas controladas pelo Docker Compose.

Plano de implementação prático para 1 desenvolvedor
--------------------------------------------------

Princípios para solo dev
  - Minimizar context switching: trabalhar em vertical slices (entrega E2E incremental).
  - Evitar múltiplos repositórios no início: monorepo com pastas por serviço facilita bootstrapping e CI simples.
  - Preferir abordagens simples para infra (Docker Compose) e mocks para integrações externas.

Fase 0 — Preparação (1-2 dias)
  - Criar monorepo/estrutura: /services/{product,inventory,order}/
  - Criar `docker-compose.dev.yml`, `.env.example`, README geral.
  - Templates mínimos Java (Maven/Gradle) com dependências básicas e um README por service.

Fase 1 — Vertical slice mínimo (2-3 semanas)
  - Implementar `product-service` com CRUD básico, migrations e testes unitários.
  - Implementar `inventory-service` com endpoints para ver/alterar estoque e reservas simples.
  - Implementar `order-service` que cria pedidos e envia evento de reserva de estoque.
  - Frontend stub: exibir produtos e permitir criar pedido (mock de pagamento).
  - Orquestração: `docker-compose` para rodar tudo localmente.

Fase 2 — Robustez e testes (2-3 semanas)
  - Testcontainers para testes de integração nos serviços.
  - Implementar retries/circuit-breaker para chamadas entre serviços.
  - Adicionar tracing e métricas básicas.
  - Criar scripts de carga simples (k6/gatling).

Fase 3 — Polimento e CI/CD (2 semanas)
  - Pipeline GitHub Actions que executa build e testes.
  - Adicionar mutation testing (PIT) nos módulos críticos.
  - Documentação (OpenAPI, README por serviço).

Detalhes de implementação e boas práticas
---------------------------------------

- Transações e reservas: não fazer reserva centralizada que bloqueie demais; preferir abordagem de confirmação via eventos (reserve-on-order, release-on-cancel) e utilizar constraints DB para evitar oversell.
- Idempotência: toda operação exposta via API deve ser idempotente quando aplicável (ex.: criação de pedido com client-generated idempotency-key).
- Eventual consistency: projetar para consistência eventual entre Order e Inventory; usar compensações quando necessário.
- Versionamento de APIs: prefixar com `/api/v1/...` e manter OpenAPI para cada serviço.

Estratégia de testes (resumida)
-------------------------------

- Unitários: JUnit 5 + Mockito; meta 80% nas camadas de domínio.
- Integração: Testcontainers para Postgres e RabbitMQ.
- Contratos: Pact para integrações críticas (Order <-> Inventory).
- Mutantes: PIT para Java; rodar em CI com política gradual (relatar, não bloquear primeiro, depois aplicar gate).

Infra mínima em dev (docker-compose)
------------------------------------

- Serviços no compose:
  - postgres
  - rabbitmq
  - product-service
  - inventory-service
  - order-service
  - frontend (dev server)
  - prometheus (opcional para depois)

Checklist rápido para o desenvolvedor solo
----------------------------------------

1. Estrutura de monorepo e templates prontos.
2. Docker Compose que roda os serviços em modo dev.
3. Product CRUD + Inventory read/write + Order create (E2E mínima).
4. Testes unitários e integração rodando localmente.
5. CI que executa build e testes básicos.

Considerações finais e roadmap de evolução
-----------------------------------------

Após validação do MVP e com mais desenvolvedores, decompor:
- payment-service (integração com gateway)
- billing-service (faturas, notas fiscais)
- customer-service (CRM e enriquecimento de clientes)
- analytics-service (relatórios e ML)

Este documento serve como blueprint de partida e pode ser atualizado à medida que aprendizados de execução surgirem.

---

Documento gerado em: 2025-10-03
