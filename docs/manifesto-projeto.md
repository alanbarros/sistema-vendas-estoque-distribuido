# Manifesto do Projeto — Sistema Distribuído de Vendas e Controle de Estoque

Este manifesto formaliza os princípios, práticas e regras de governança que guiarão o desenvolvimento, operação e manutenção do sistema distribuído de vendas e controle de estoque.

1. Princípios Fundamentais
--------------------------

- Responsabilidade Única (SRP): cada serviço implementa um único domínio/contrato. Serviços grandes demais serão decompostos.
- Contratos Claros e Versionados: todas as APIs públicas e eventos possuem especificação (OpenAPI / AsyncAPI) e versão semântica.
- Observabilidade Nativa: logs estruturados, métricas Prometheus e tracing distribuído (Jaeger/Zipkin) são requisitos de todos os serviços.
- Testabilidade e Automação: código sem testes automatizados não é aceito. Testes unitários, integração, performance e mutantes compõem a suíte.
- Segurança por Padrão: transporte TLS, autenticação centralizada, princípios least-privilege e validação de entrada rigorosa.
- Design para Resiliência: circuit breakers, retries com backoff, idempotência e fallback onde aplicável.
- Infra como Código: toda configuração de infraestrutura de desenvolvimento e testes em Docker Compose; infraestrutura de produção declarada via IaC (ex.: Terraform) quando aplicável.

2. Escolhas Tecnológicas (princípios de seleção)
-----------------------------------------------

- Backend: Java 25 como linguagem principal; frameworks escolhidos devem ter suporte comprovado a Java 25.
- Frontend: React + TypeScript; prioridade em UX e performance.
- Banco: PostgreSQL como primário; cada serviço decide se precisa de banco próprio ou compartilhado com justificativa de isolamento.
- Mensageria: iniciar com RabbitMQ em dev; compatibilizar adaptadores para Kafka em ambientes de escala.
- Containerização: imagens Docker reproducíveis e imutáveis; usar manifests multi-stage para builds otimizados.

3. Regras de Governança de Código
---------------------------------

- Convenção de Commits: adotar Conventional Commits para facilitar changelogs e automações.
- Pull Requests (PR)
  - PRs devem ter descrição clara, motivo e checklist de QA.
  - PR pequeno é melhor — preferir mudanças atômicas e revisáveis.
  - Ao menos uma revisão de outro desenvolvedor é obrigatória.
  - PR só pode ser mergeado após CI verde e aprovação de revisor.
  - Merges para `main` via pull request somente; `main` sempre deve estar em estado deployable.

- Branching
  - `main`: código pronto para release/produção.
  - `develop` ou branches de feature conforme fluxo da equipe.
  - Releases via tags semânticas (vMAJOR.MINOR.PATCH).

4. Regras de CI/CD
------------------

- Pipeline mínimo em PR: lint, build, testes unitários, análise estática e execução de mutation tests (ou um gate resumido que verifica mutation score para módulos críticos).
- Pipeline de release: build de imagens Docker, execução de testes de integração, deploy para ambiente de staging e execução de testes de performance básicos.
- Artefatos versionados e armazenados em registry privado (ou GitHub Packages/Container Registry).

5. Critérios de Qualidade e Métricas
-----------------------------------

- Cobertura de testes unitários: meta inicial 80% nas camadas de domínio/serviços críticos.
- Mutation score (PIT): objetivo >= 60% inicialmente; evoluir conforme maturidade.
- Latência média de endpoints críticos: < 200ms sob carga normal; definir SLAs por endpoint.
- SLOs e SLAs documentados: erros aceitáveis, disponibilidade alvo (ex.: 99.9% para serviços críticos após MVP).

6. Requisitos de Segurança e Conformidade
-----------------------------------------

- TLS obrigatório entre componentes; segredos nunca persistidos em texto (usar secrets manager em produção).
- Autenticação centralizada (OAuth2/OpenID Connect). Roles e scoping mínimo por serviço.
- Sanitização e validação de inputs em todas as entradas públicas.
- Rotina de atualização de dependências e análise de vulnerabilidades automatizada (Dependabot, Snyk, etc.).

7. Observabilidade e Operações
------------------------------

- Todos os serviços expõem endpoint `/actuator/prometheus` ou equivalente para métricas.
- Tracing distribuído habilitado por padrão em requests que cruzam limites de serviço.
- Logs estruturados em JSON, com correlação por traceId/requestId.
- Alertas em métricas críticas (erros 5xx, latência alta, filas enfileiradas) com playbooks de resposta.

8. Gestão de APIs e Contratos
----------------------------

- Publicar OpenAPI e AsyncAPI em repositório `docs/openapi/` e gerenciar breaking changes por versionamento major.
- Testes de contrato (consumer-driven contracts) com Pact para integrações críticas.

9. Dependências e Atualizações
------------------------------

- Dependências com vulnerabilidades bloqueiam merge para `main` até mitigar ou documentar aceitação de risco.
- Ciclo de atualização dependências: manter dependências principais atualizadas trimestralmente, revisões de segurança contínuas.

10. Políticas de Release e Rollback
----------------------------------

- Releases pequenas e frequentes.
- Deploy canary/blue-green em produção quando possível.
- Planos claros de rollback com banco de dados (backups, migrations reversíveis ou scripts de correção).

11. Onboarding e Documentação
-----------------------------

- README em cada serviço com: propósito, como rodar localmente (Docker Compose), endpoints principais, contrato, e checklist de testes.
- `docs/arquitetura/` com diagramas de domínio e sequência.

12. Exceções e Governança de Mudanças
-------------------------------------

- Mudanças que afetam contrato público (API/Events) requerem pelo menos 2 revisores e anuncio de breaking change com plano de migração.
- Grandes mudanças arquiteturais devem passar por um RFC (Request For Change) e aprovação da equipe de arquitetura.

Aceitação do Manifesto
----------------------

O manifesto é aceito quando:

- A liderança de produto e a equipe técnica validarem os princípios em reunião de kickoff.
- As primeiras definições de CI e templates de serviço (boilerplate) estiverem disponíveis no repositório.

---

Documento gerado em: 2025-10-03
