## US-005 — Testes e Documentação para MVV

Resumo
------
Adicionar testes automatizados e documentação mínima necessária para validar o MVV.

BDD (Cenários)
--------------
Scenario: Execução de testes unitários
  Given que o código está presente
  When eu executar `mvn test` (ou equivalente) nos serviços
  Then os testes unitários devem ser executados com sucesso

Scenario: Execução de teste E2E
  Given que o docker-compose está em execução
  When eu executar o script de teste E2E
  Then o fluxo criar pedido e reserva de estoque será validado

Critérios de Aceite
-------------------
- Testes unitários cobrindo regras de domínio básicas
- Testes de integração E2E com Testcontainers ou compose
- Documentação: README com passos de execução, OpenAPI mínimo e collection Postman/Curl

Definition of Ready
-------------------
- Estrutura de testes definida (frameworks escolhidos)

Definition of Done
------------------
- Pipeline local executa testes unitários
- Scripts para rodar testes E2E disponíveis e documentados
