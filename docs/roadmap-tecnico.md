# Roadmap Técnico — Sistema Distribuído de Vendas e Controle de Estoque

Este roadmap organiza milestones, backlog inicial, entregáveis do MVP e estimativas de esforço para permitir a construção do sistema descrito no épico.

Visão geral do roadmap
----------------------

Horizonte: 0 — 6 meses (foco em MVP e infra de suporte). O roadmap assume uma equipe pequena (2-5 desenvolvedores) e prioriza entregas incrementais e testáveis.

Milestones principais
---------------------

1. Inicialização e PoC (Semana 0-2)
   - Entregáveis:
     - Repositório com estrutura inicial e templates de serviço.
     - `docker-compose.dev.yml` com Postgres, RabbitMQ, product-service stub, inventory-service stub e frontend stub.
     - Documentos: `docs/epico-sistema-vendas-estoque.md`, `docs/manifesto-projeto.md` (concluídos).
   - Objetivo: validar stack (Java 25, Postgres, RabbitMQ, React) e fluxo de bootstrapping.
   - Estimativa: 1-2 semanas.

2. MVP Básico (Semana 2-8)
   - Entregáveis:
     - Product Service: CRUD de produtos, OpenAPI, migrations e testes unitários.
     - Inventory Service: CRUD de locais e estoque, reserva simples, eventos de estoque.
     - Order Service (mínimo): criar pedido, reservar estoque via evento, status de pedido.
     - Frontend básico: fluxo de listagem de produtos, criar pedido e confirmar compra (mock de pagamento).
     - CI básico: build + testes unitários + publish de imagem snapshot.
   - Objetivo: fluxo de venda end-to-end localmente com Docker Compose.
   - Estimativa: 4-6 semanas.

3. Testes, Observabilidade e Harden (Semana 8-12)
   - Entregáveis:
     - Integração com Prometheus, Grafana e Jaeger (dev-staging).
     - Testcontainers para testes de integração em CI.
     - Testes de performance (scripts Gatling/k6) para endpoints críticos.
     - Introdução a mutation testing (PIT para Java nos módulos principais).
   - Objetivo: garantir observabilidade, validação de performance e robustez dos testes.
   - Estimativa: 3-4 semanas.

4. Produção mínima e Pipeline (Semana 12-20)
   - Entregáveis:
     - Pipeline de release (GitHub Actions): build, teste, imagem, deploy para staging.
     - Migrations robustas e plano de backup PostgreSQL.
     - Política de secrets e configuração (ex.: HashiCorp Vault ou envs seguros).
   - Objetivo: tornar o sistema pronto para deploy controlado, com rollback e planejamento de produção.
   - Estimativa: 4-6 semanas.

Backlog inicial (priorizado)
---------------------------

Top prioridades (MVP)

1. Infra de dev: `docker-compose.dev.yml`, `.env.example`, scripts de bootstrap.
2. Product Service (Java 25): modelagem, migrations, CRUD, OpenAPI, testes unitários.
3. Inventory Service (Java 25): modelagem de local, reservas, eventos de estoque, testes unitários.
4. Order Service (Java 25): criar pedido, fluxo de reserva, eventos, idempotência.
5. Frontend (React + TS): listagem, detalhe, carrinho e checkout (mock pagamento).
6. CI mínimo: lint, build e testes unitários.

Secundárias

7. Observability (Prometheus/Grafana/Jaeger) em dev.
8. Testcontainers e contratos OpenAPI (testes de integração).
9. Testes de performance (scripts e diretrizes de execução).
10. Mutation testing (PIT) e gates na pipeline para módulos críticos.

Entregáveis do MVP (definição concisa)
------------------------------------

- Serviços: Product, Inventory, Order, Auth (mock/Keycloak), Frontend.
- Funcionalidade mínima: cadastro de produto, gerenciamento de estoque, criação de pedido com reserva e confirmação.
- Infra: Docker Compose com serviços, Postgres com migrations, RabbitMQ (ou broker), CI que executa build e testes.
- Testes: suite unitária para serviços críticos, scripts básicos de performance e smoke tests end-to-end.

Critérios de aceitação do MVP
-----------------------------

- Fluxo de compra end-to-end executável localmente com Docker Compose.
- Testes unitários passando e cobertura mínima nas camadas de domínio.
- Scripts de carga (gatling/k6) que executam sem erro em staging e relatam latência e throughput.
- Observability mínima funcionando em dev (métricas + tracing).

Estimativas e suposições
------------------------

- Equipe: 2-5 devs full-stack (ou combinação de backend + frontend + devops).
- Velocidade estimada: sprints de 2 semanas. As estimativas por milestone assumem foco dedicado em features listadas.
- Estimativas são conservadoras para primeira iteração; podem ser refinadas após PoC.

Dependências externas e riscos
------------------------------

- Dependências de terceiros (gateways de pagamento, emissão fiscal) podem atrasar entregas do MVP. Mitigação: usar mocks/adapters e integrar por fase.
- Compatibilidade Java 25: algumas bibliotecas podem não ter suporte pleno; mitigar com PoC e, se necessário, adotar Quarkus/Micronaut ou Java LTS como fallback.
- Risco de complexidade de microserviços: iniciar com serviços mínimos e consolidar boundaries antes de decompor demais.

Métricas de sucesso e KPIs para roadmap
---------------------------------------

- Tempo de entrega do MVP: < 12 semanas desde PoC.
- Taxa de sucesso do CI: 100% (passar no pipeline antes de merge).
- Latência API crítica média: < 200ms (meta inicial).
- Mutation score: >= 60% nos módulos críticos após a fase de testes.

Próximas ações imediatas (curto prazo)
-------------------------------------

1. Implementar PoC e `docker-compose.dev.yml` (prioridade máxima).
2. Criar templates/boilerplate para serviços Java 25 (Maven/Gradle) com README e testes básicos.
3. Definir OpenAPI para Product Service e Inventory Service.
4. Configurar pipeline CI simples (GitHub Actions) que rode build e testes unitários.

---

Documento gerado em: 2025-10-03
