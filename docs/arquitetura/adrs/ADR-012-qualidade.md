# ADR-012: Testes e qualidade no CI

- **Status:** Aceita
- **Data:** 2026-12

## Contexto

O enunciado exige testes unitários em todos os serviços, pelo menos um fluxo completo testado com BDD, 80% de cobertura por serviço e validação de qualidade com SonarQube ou similar no CI. Na Fase 3, o monolito já tinha 335 testes com JUnit 5, Mockito e MockMvc.

## Decisão

- **JUnit 5 e Mockito** para os testes unitários, como na Fase 3.
- **JaCoCo** com regra de 80% de cobertura de linhas e de branches no `mvn verify`. Abaixo disso, o build falha.
- **Cucumber**, com os cenários em português (`# language: pt`), no OS Service, porque é onde a saga é orquestrada. Os cenários cobrem o caminho feliz, as compensações de falta de peça e de cancelamento durante a execução, e o pagamento recusado que é tentado de novo. Os participantes da saga são simulados no nível das mensagens: o teste lê os comandos gravados na outbox e entrega as respostas ao orquestrador, com os mesmos campos do Billing e do Execution.
- **Testes de integração sem Docker**: H2 em modo PostgreSQL com as migrations reais no OS e no Billing, DynamoDB Local embutido no Execution e WireMock no lugar do Mercado Pago. Testcontainers com PostgreSQL e LocalStack ficaria mais perto do real, mas deixaria o build mais lento e dependente de Docker na máquina de cada um.
- **SonarCloud**, gratuito para repositórios públicos. A análise roda no CI de cada serviço e importa o relatório do JaCoCo. O plano gratuito só analisa a `main`, então o quality gate roda no deploy de prod e bloqueia o deploy se for reprovado.

## Consequências

- Cobertura abaixo de 80% reprova o build em qualquer branch. O quality gate reprovado só aparece depois do merge na `main`, e barra o deploy.
- O README de cada serviço mostra os badges de cobertura e de quality gate do SonarCloud como evidência.
- O SQS e o PostgreSQL de verdade só são exercitados no deploy em dev, com o teste de fumaça e o fluxo completo pela collection.
