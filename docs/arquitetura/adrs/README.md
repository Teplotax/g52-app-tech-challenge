# ADRs

*Architecture Decision Records*: decisões arquiteturais já tomadas e vigentes, no formato de Michael Nygard (contexto, decisão e consequências).

| ADR | Decisão | Fase | Status |
|---|---|---|---|
| [ADR-001](ADR-001-comunicacao-sincrona.md) | Comunicação síncrona REST via API Gateway | 3 | Aceita; entre serviços, substituída pela [RFC-005](../rfcs/RFC-005-mensageria.md) |
| [ADR-002](ADR-002-hpa.md) | Escalabilidade com HPA e Cluster Autoscaler | 3 | Aceita |
| [ADR-003](ADR-003-ambientes.md) | Ambientes dev, hom e prod | 3 | Aceita |
| [ADR-004](ADR-004-segredos-da-lambda.md) | Segredos da Lambda por variável de ambiente | 3 | Aceita; credencial do RDS e VPC removidas pela ADR-011 |
| [ADR-005](ADR-005-observabilidade.md) | Observabilidade com New Relic | 3 | Aceita |
| [ADR-006](ADR-006-autorizacao-por-role.md) | Autorização por roles CLIENTE e ADMIN | 3 | Aceita |
| [ADR-007](ADR-007-divisao-em-microsservicos.md) | Divisão em três microsserviços | 4 | Aceita |
| [ADR-008](ADR-008-banco-por-servico.md) | Banco por serviço: PostgreSQL e DynamoDB | 4 | Aceita |
| [ADR-009](ADR-009-cluster-compartilhado.md) | Cluster EKS compartilhado e ALB único | 4 | Aceita |
| [ADR-010](ADR-010-outbox-e-idempotencia.md) | Outbox e consumidores idempotentes | 4 | Aceita |
| [ADR-011](ADR-011-projecao-de-clientes-na-lambda.md) | Projeção de clientes na Lambda de autenticação | 4 | Aceita |
| [ADR-012](ADR-012-qualidade.md) | Testes e qualidade no CI | 4 | Aceita |
| [ADR-013](ADR-013-mercado-pago.md) | Pagamento com Mercado Pago Checkout Pro | 4 | Aceita |

As decisões da saga (orquestração) e da mensageria (SQS) foram discutidas como RFC, com as alternativas: [RFC-004](../rfcs/RFC-004-estrategia-da-saga.md) e [RFC-005](../rfcs/RFC-005-mensageria.md).
