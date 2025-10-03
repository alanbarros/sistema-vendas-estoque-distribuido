## US-004 — Frontend: Listagem de produtos e fluxo de checkout básico

Resumo
------
Criar uma interface React mínima que lista produtos, permite adicionar ao carrinho e enviar pedido para checkout (integração com order-service).

BDD (Cenários)
--------------
Scenario: Listar produtos
  Given que existem produtos seed
  When eu acessar a página inicial
  Then verei a lista de produtos com nome, preço e botão 'Adicionar ao carrinho'

Scenario: Fluxo de checkout
  Given que eu tenho itens no carrinho
  When eu clicar em 'Checkout' e confirmar
  Then o frontend chamará POST /api/v1/orders e exibirá sucesso ou erro

Critérios de Aceite
-------------------
- Frontend em React + TypeScript com componentes básicos
- Integrado com product-service (GET) e order-service (POST)
- Exibir mensagens claras de sucesso/erro
- Testes unitários básicos com React Testing Library

Definition of Ready
-------------------
- Endpoints de product e order disponíveis
- Design simples definido (mockups não necessários)

Definition of Done
------------------
- Frontend rodando via `npm run dev` ou via container no compose
- Fluxo E2E testado manualmente
- Testes unitários passando
