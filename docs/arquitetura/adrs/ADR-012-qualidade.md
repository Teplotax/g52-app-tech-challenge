# ADR-012: Testes e qualidade no CI

- **Status:** Aceita
- **Data:** 2026-12

## Contexto

O enunciado exige testes unitários em todos os serviços, pelo menos um fluxo completo testado com BDD, 80% de cobertura por serviço e validação de qualidade com SonarQube ou similar no CI. Na Fase 3, o monolito já tinha 335 testes com JUnit 5, Mockito e MockMvc.

## Decisão

- **JUnit 5 e Mockito** para os testes unitários, como na Fase 3.
- **JaCoCo** com regra de 80% de cobertura de linhas e de branches no `mvn verify`. Abaixo disso, o build falha.
- **Cucumber**, com os cenários em português (`# language: pt`), no OS Service, porque é onde a saga é orquestrada. Os cenários cobrem o caminho feliz, as compensações de falta de peça e de cancelamento durante a execução, e o pagamento recusado que é tentado de novo. Os participantes da saga são simulados no nível das filas: os testes publicam as respostas na `os-saga-replies` do LocalStack.
- **Testcontainers** com PostgreSQL e LocalStack (SQS e DynamoDB) nos testes de integração.
- **SonarCloud**, gratuito para repositórios públicos. A análise roda no CI de cada serviço e importa o relatório do JaCoCo. O quality gate é um check obrigatório na proteção da `main`.

## Consequências

- Um PR não entra na `main` com cobertura abaixo de 80% ou com o quality gate reprovado.
- O README de cada serviço mostra os badges de cobertura e de quality gate do SonarCloud como evidência.
- Os testes com Testcontainers precisam de Docker no runner. O `ubuntu-latest` do GitHub Actions já tem.
