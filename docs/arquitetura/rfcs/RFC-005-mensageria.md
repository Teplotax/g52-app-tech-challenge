# RFC-005: Mensageria

- **Status:** Aceita
- **Autores:** Grupo 52
- **Data:** 2026-12

## Contexto

Na Fase 3, toda a comunicação era REST síncrono ([ADR-001](../adrs/ADR-001-comunicacao-sincrona.md)). Na Fase 4, a saga precisa de comunicação assíncrona entre os serviços: um serviço fora do ar não pode derrubar o fluxo, e as mensagens precisam sobreviver a reinícios. O enunciado cita RabbitMQ, Kafka e SQS.

Restrições do grupo:

- Custo: os ambientes dev e prod são destruídos quando não estão em uso, e só o hom fica de pé.
- Operação: a equipe é pequena, e o cluster já hospeda os três serviços, o MailPit e o New Relic.
- Volume: algumas centenas de OS por dia, mesmo em escala nacional.

## Proposta

**Amazon SQS**, com filas standard e DLQ:

- Uma fila de comandos por serviço participante (`billing-commands`, `execution-commands`) e uma fila de respostas do orquestrador (`os-saga-replies`).
- Uma fila de eventos de cliente para a Lambda de autenticação (`auth-clientes`).
- Todas as filas são criadas pelo repositório `g52-infra-sqs-tech-challenge`. A proposta original deixava cada fila no Terraform do serviço que a consome; isso mudou em 21/12/2026, para a fila da Lambda e as DLQs ficarem junto das outras e não dependerem do ciclo de vida de um serviço.
- Acesso por IRSA, com uma role por service account, sem chave de acesso no cluster.
- Spring Cloud AWS (`@SqsListener` e `SqsTemplate`) nos serviços Java.

## Alternativas consideradas

| Alternativa | Prós | Contras |
|---|---|---|
| RabbitMQ no cluster (usado nas aulas) | Exchanges e roteamento flexíveis; roda igual no docker-compose | Mais um stateful no EKS, com volume, backup e atualização por nossa conta; se o pod cair, as filas param; precisa de usuário e senha como segredo |
| Amazon MQ (RabbitMQ gerenciado) | Gerenciado, mesmo protocolo das aulas | Instância cobrada por hora mesmo parada (cerca de US$ 25 por mês na menor), por ambiente |
| Kafka (MSK ou no cluster) | Retenção e replay de eventos; alto volume | Muito acima do volume da oficina; MSK é o mais caro; no cluster, exige Zookeeper ou KRaft e bastante memória |
| SNS com SQS (fan-out) | Um evento para vários consumidores | Na saga orquestrada cada comando tem um só destino; fica como evolução se surgir um segundo consumidor |
| SQS (proposta) | Gerenciado, sem servidor; DLQ e redrive nativos; custo praticamente zero (1 milhão de requisições grátis por mês); IAM em vez de senha; integra com Lambda | Sem roteamento por tópico; entrega pelo menos uma vez e sem ordem (exige idempotência); no ambiente local depende do LocalStack |

## Decisão

Amazon SQS com filas standard, uma fila de entrada por consumidor e DLQ com `maxReceiveCount` 5. Os detalhes estão em [mensagens.md](../mensagens.md).

FIFO foi descartado. A saga tem no máximo um comando pendente por OS, então a ordem já é garantida pelo orquestrador. FIFO limitaria a vazão e não evitaria a duplicidade causada por reenvio do produtor.

## Consequências

- Nenhum componente de mensageria para operar no cluster.
- Os consumidores precisam ser idempotentes, e os produtores usam outbox para não perder mensagens ([ADR-010](../adrs/ADR-010-outbox-e-idempotencia.md)).
- O docker-compose local ganha o LocalStack para SQS e DynamoDB.
- A [ADR-001](../adrs/ADR-001-comunicacao-sincrona.md) continua valendo para a entrada (cliente e equipe via Gateway). Entre os serviços, a comunicação passa a ser por mensagens.
- O New Relic não propaga o trace pelo SQS sozinho. Os serviços inserem e leem o cabeçalho de distributed tracing nos atributos da mensagem.
