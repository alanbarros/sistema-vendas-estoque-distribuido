## US-000 — Infra: Bootstrap de desenvolvimento (Docker Compose)

Resumo
------
Criar a infraestrutura mínima de desenvolvimento para rodar o MVV localmente usando Docker Compose.

BDD (Cenários)
--------------
Scenario: Subir ambiente de desenvolvimento
  Given que eu tenho Docker e Docker Compose instalados
  When eu executar `docker-compose up -d` na raiz do projeto
  Then Postgres, RabbitMQ (opcional), product-service (stub), inventory-service (stub), order-service (stub) e frontend estarão em execução

Critérios de Aceite
-------------------
- `docker-compose up -d` sobe os containers sem erros
- Postgres responde em `localhost:5432` (ou porta configurada)
- Endpoints stub dos serviços respondem 200 para healthcheck
- Existe `.env.example` com variáveis necessárias

Definition of Ready
-------------------
- Acesso ao repositório e permissão para criar arquivos
- Especificação das imagens a usar (openjdk:25, node, postgres)

Definition of Done
------------------
- `docker-compose.dev.yml` adicionado no repositório
- Documentação em `docs/README.md` com comando de bootstrap e variáveis .env
- Teste manual documentado que valida os containers
