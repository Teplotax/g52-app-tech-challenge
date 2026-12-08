# ADR-011: Projeção de clientes na Lambda de autenticação

- **Status:** Aceita
- **Data:** 2026-12

## Contexto

Na Fase 3, a Lambda de autenticação consultava a tabela `clientes` direto no RDS, para validar se o CPF existe e está ativo. Na Fase 4, esse banco passa a ser exclusivo do OS Service, e nenhum outro componente pode acessá-lo.

A Lambda roda em subnets privadas, sem NAT ([ADR-004](ADR-004-segredos-da-lambda.md)). Ela não alcança o ALB público nem a API do SQS. Chamar o OS Service por REST exigiria NAT Gateway ou um ALB interno com VPC Link.

## Decisão

A Lambda passa a ter uma **projeção própria** dos clientes, em uma tabela DynamoDB `g52-clientes-auth-{env}`, com documento, tipo de documento, situação e ID do cliente.

- O OS Service publica `ClienteAtualizado` e `ClienteRemovido` na fila `auth-clientes` a cada mudança de cadastro, pela outbox.
- A própria Lambda de autenticação é acionada pela fila (event source mapping) e grava na tabela. Quem lê a fila é o serviço Lambda, e não a função, então não é preciso endpoint de SQS na VPC.
- Para alcançar o DynamoDB, a VPC ganha um gateway endpoint, que é gratuito.
- Na primeira subida, o OS Service publica um evento por cliente já existente, para preencher a tabela.

## Consequências

- A Lambda não tem mais credencial do RDS nem precisa do security group do banco.
- Custo zero: DynamoDB on-demand e gateway endpoint gratuitos.
- A projeção tem consistência eventual. Um cliente recém-cadastrado consegue gerar o token alguns segundos depois. Um cliente desativado perde o acesso no próximo login, mas os tokens já emitidos valem até expirar (1 hora).
- Se a fila parar, a Lambda continua autenticando com a última versão da projeção, e o alerta de DLQ avisa a equipe.
