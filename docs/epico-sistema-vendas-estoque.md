# Épico: Sistema Distribuído de Vendas e Controle de Estoque

Visão geral
-----------

Construir um sistema de vendas e controle de estoque completo, distribuído e modular, baseado em princípios de responsabilidade única e arquitetura de microserviços. O backend será majoritariamente em Java 25, o frontend em React, o banco de dados primário PostgreSQL. A infraestrutura deve ser orquestrada via Docker Compose para desenvolvimento e testes locais, com caminhos claros para CI/CD e produção.

Manifesto do projeto
--------------------

- Arquitetura por domínios e responsabilidade única: cada serviço terá um único propósito e contrato bem definido.
- Observabilidade, testabilidade e segurança desde o início.
- Preferência por convenções claras e APIs explícitas (REST/HTTP + eventos assíncronos onde necessário).
- Automação: testes automatizados (unitários, integração, performance e mutantes) e pipelines reproducíveis.
- Infra reproducível localmente com Docker Compose; produção com orquestração compatível (Kubernetes / Docker Swarm) como evolução.
- Usabilidade e experiência do desenvolvedor: bootstrapping rápido, dados de exemplo e documentação.

Escopo (macro)
---------------

1. Catálogo de Produtos
   - Cadastro, edição, controle de variantes (unidade, SKU), categorias, imagens e atributos.
2. Gestão de Estoque
   - Localização (estoques por filial/depósito), movimentações de entrada/saída, reserva de estoque para pedidos, regras de reabastecimento.
3. Vendas e Pedidos
   - Criação de pedidos (venda presencial, e-commerce, API), cálculo de preços, descontos, impostos, status de pedido, histórico.
4. Pagamentos e Faturamento
   - Integração com gateways (interface), geração de faturas, notas fiscais (integração com serviços externos conforme país/região).
5. Clientes e Usuários
   - Gestão de clientes, autenticação/autorização (roles), integrações B2B se necessário.
6. Relatórios e Dashboards
   - Vendas, giro de estoque, alertas de ruptura, forecast básico.
7. Integrações e API pública
   - Webhooks, APIs REST versionadas e events (por exemplo, via message broker) para integrações.

O que fica fora do escopo inicial (MVP)
------------------------------------

- Alta disponibilidade multi-região e estratégias complexas de failover (pode ser roadmap).
- Suporte a múltiplas moedas e fiscalizações internacionais profundas no MVP (planejar para fase seguinte).

Arquitetura proposta
--------------------

- Padrão: Microserviços com bounded contexts. Cada contexto é um serviço independente com seu próprio esquema de persistência onde fizer sentido.
- Gateway/API Gateway: roteamento, autenticação, rate limiting.
- Serviço de Autenticação/Autorização: OAuth2/OpenID Connect (ex.: Keycloak) ou Spring Authorization Server.
- Comunicação síncrona: REST/HTTP (JSON). Comunicação assíncrona: broker (Kafka ou RabbitMQ) para eventos de domínio (venda realizada, estoque reservado, etc.).
- Persistência primária: PostgreSQL. Estratégia: schema por serviço ou database por serviço conforme necessidade de isolamento.
- Observabilidade: logs estruturados (JSON), tracing distribuído (Jaeger/Zipkin), métricas (Prometheus + Grafana).

Tecnologias sugeridas
---------------------

- Backend: Java 25 com framework que suporte microservices e Java 25 (ex.: Spring Boot moderno compatível, Quarkus ou Micronaut). Preferir soluções com bom ecossistema para testes e observabilidade.
- Frontend: React (Vite ou Create React App), TypeScript, React Query ou SWR para fetch de dados, React Router, component library (ex.: Radix + Tailwind/CSS-in-JS) e testes com Jest + React Testing Library.
- Banco: PostgreSQL (12+), com uso de migrations (Flyway ou Liquibase).
- Mensageria: Kafka (para escala) ou RabbitMQ (mais simples). Começar com RabbitMQ no compose e ter adaptadores para Kafka em produção, se necessário.
- Orquestração local: Docker Compose (versões 3.8+). CI/CD: GitHub Actions / GitLab CI com runners.
- Testes: JUnit 5 + Mockito para unitários; Testcontainers para testes de integração; Gatling ou k6 para performance; PIT (PITest) para testes mutantes (Java) e Stryker para JS/TS.

Contratos e contratos de API (mini-contrato)
-----------------------------------------

- API de Produtos (REST)
  - GET /api/v1/products -> lista paginada
  - GET /api/v1/products/{id} -> detalhes
  - POST /api/v1/products -> cria produto
  - PUT /api/v1/products/{id} -> atualiza

- Evento: ProductStockChanged
  - payload: { productId: UUID, sku: string, delta: int, newStock: int, locationId: UUID, timestamp: ISO8601 }

Requisitos não-funcionais mínimos
---------------------------------

- Escalabilidade: cada serviço independente escalável horizontalmente.
- Performance: latência de APIs críticas < 200ms (pico testado), throughput definido por serviço.
- Segurança: TLS em trânsito, autenticação/authorização centralizada, proteção contra ataques comuns (OWASP Top10).
- Observabilidade: 100% dos serviços expõem métricas Prometheus, tracing e logs centralizados.
- Testes: cobertura unitária mínima 80% nas camadas de domínio e serviços críticos; mutation score alvo >= 60% inicialmente.

Estratégia de testes
--------------------

1. Testes unitários (Java)
   - JUnit 5 + Mockito/Mockk para mocks; asserts com AssertJ.
   - Cobertura com Jacoco; integração com CI para bloquear merge se abaixo de limites.
2. Testes de integração
   - Testcontainers para rodar PostgreSQL/RabbitMQ localmente em testes.
   - Testes de contrato com Pact (se houver integrações externas).
3. Testes de performance
   - Gatling ou k6 para scripts de carga; incluir cenários: catálogo, criação de pedidos, checkout.
   - Métricas alvo e SLAs para cada cenário.
4. Testes mutantes
   - Java: PIT (PIT Mutation Testing) integrando com Maven/Gradle para medir resistência dos testes.
   - Frontend: Stryker para mutation testing em JS/TS.
5. Testes end-to-end (opcional no MVP)
   - Cypress ou Playwright para fluxos críticos (fluxo de venda e reserva de estoque).

Infra e orquestração (Docker Compose)
-------------------------------------

- Arquivo base: docker-compose.yml para desenvolvimento com serviços:
  - postgres (volume persisted)
  - rabbitmq (ou kafka)
  - api-gateway (opcional para dev)
  - auth (keycloak ou mock)
  - product-service
  - inventory-service
  - order-service
  - frontend (servindo build ou dev server)
  - observability: prometheus, grafana, jaeger (opcional em dev)

- Recomendações de volumes e redes definidas no compose, variáveis de ambiente via .env e exemplos .env.example.

Contrato de qualidade e governança de código
-------------------------------------------

- PRs com CI verde obrigatório: lint, build, testes unitários e análise de mutation score (onde aplicável).
- Convenção de commits (Conventional Commits).
- Revisões de arquitetura para mudanças de contrato público.

Aceitação do épico (critérios de sucesso)
-----------------------------------------

- Conjunto mínimo de serviços implementados e orquestrados via Docker Compose para: catálogo, inventário, pedidos, autenticação e frontend com fluxo de compra funcional no ambiente local.
- Testes unitários com cobertura mínima acordada e scripts de performance executáveis.
- Documentação do contrato das APIs e arquivos de bootstrap (/docs, OpenAPI specs).

Riscos e mitigação
------------------

- Compatibilidade Java 25: verificar suporte das dependências (Spring Boot, bibliotecas). Mitigar com uso de versões de frameworks compatíveis ou escolher Quarkus/Micronaut se houver incompatibilidade.
- Complexidade de microsserviços: começar com corte vertical por domínio e evoluir para mais serviços conforme necessidade.
- Integrações externas (pagamento, fiscal): risco regulatório e atraso; planejar como adapters com contratos bem definidos.

Próximos passos (Visão de Negócio)
---------------------------------

1. Validar MVP com stakeholders: definir restrições funcionais do MVP (ex.: somente venda presencial + API de pedidos).
2. Priorizar canais de venda (POS, e-commerce, API B2B).
3. Definir KPIs iniciais: tempo de checkout, taxa de ruptura de estoque, tempo médio de entrega.
4. Planejar go-to-market: integração com meios de pagamento e emissão fiscal mínima.

Próximos passos (Visão Técnica)
------------------------------

1. Prova de Conceito (1-2 semanas)
   - Implementar product-service e inventory-service mínimos em Java 25 com endpoints CRUD e eventos de estoque.
   - Docker Compose com Postgres e RabbitMQ e frontend stub.
   - Testes unitários básicos e pipeline CI simples.

2. Definir contratos (OpenAPI) e capturar em /docs/openapi/

3. Configurar CI/CD básico (GitHub Actions)
   - Build, testes unitários, análise estática, e publish de imagens Docker em registo privado.

4. Observability e testes de carga
   - Configurar Prometheus/Grafana e criar primeiros dashboards.
   - Criar scripts Gatling para cenários-chave.

5. Plano de migração para produção
   - Checklist de segurança, backup e restore do PostgreSQL, políticas de retenção de logs e métricas.

Contrato técnico mínimo (MVP)
---------------------------

- APIs REST para produtos, estoque e pedidos com OpenAPI.
- Base de dados PostgreSQL local com migrations automatizadas.
- Docker Compose para orquestração local com exemplos de .env.
- Pipeline CI que executa build, testes unitários e publica imagem snapshot.

Edge cases e considerações
-------------------------

- Falhas de comunicação entre serviços: implementar retries exponenciais e circuit breakers (Resilience4j).
- Condições de corrida em reserva de estoque: usar transações e/ou mensagens para garantir idempotência e consistência eventual.
- Operações de bulk (ex.: importação de catálogo): processar em batches e offload para jobs assíncronos.

Resumo e entregáveis iniciais
---------------------------

- Arquivo: `docs/epico-sistema-vendas-estoque.md` (este documento)
- Próximo entregável sugerido: `docs/roadmap-tecnico.md` com tarefas técnicas inicializadas e definições de APIs (OpenAPI) + `docker-compose.dev.yml` para bootstrapping local.

Observações finais / Assunções
-----------------------------

- Assumo que a equipe aceitará Java 25 como runtime principal; caso haja restrições operacionais (por exemplo, suporte de frameworks), podemos adaptar para a versão LTS mais próxima.
- Docker Compose é o requisito mínimo para orquestração local; em produção, recomenda-se Kubernetes ou outros orquestradores.

---

Documento gerado em: 2025-10-03
