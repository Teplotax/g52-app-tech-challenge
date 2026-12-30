# ADR-011: Projeção de clientes na Lambda de autenticação

- **Status:** Aceita
- **Data:** 2026-12

## Contexto

Na Fase 3, a Lambda de autenticação consultava a tabela `clientes` direto no RDS, para validar se o CPF existe e está ativo. Na Fase 4, esse banco passa a ser exclusivo do OS Service, e nenhum outro componente pode acessá-lo.

Na Fase 3 a Lambda roda em subnets privadas, sem NAT, só para alcançar o RDS ([ADR-004](ADR-004-segredos-da-lambda.md)). De lá ela não alcança o ALB público nem a API do SQS. Chamar o OS Service por REST exigiria NAT Gateway ou um ALB interno com VPC Link.

## Decisão

A Lambda passa a ter uma **projeção própria** dos clientes, em uma tabela DynamoDB `g52-clientes-auth-{env}`, com documento, tipo de documento, situação e ID do cliente.

- O OS Service publica `ClienteAtualizado` e `ClienteRemovido` na fila `auth-clientes` a cada mudança de cadastro, pela outbox.
- A própria Lambda de autenticação é acionada pela fila (event source mapping) e grava na tabela. Mensagem fora de ordem é descartada pela data do evento.
- Sem o RDS, a Lambda não precisa de mais nada na VPC e **sai dela**. O acesso ao DynamoDB é controlado por IAM.
- Na primeira subida, o OS Service publica um evento por cliente já existente, para preencher a tabela.

## Consequências

- A Lambda não tem mais credencial do RDS, security group nem subnets, e não depende do banco para subir. Precisa só da fila.
- O destroy fica mais rápido, porque não espera a AWS soltar as interfaces de rede da função.
- O token do cliente deixa de levar nome e e-mail, que nenhum serviço usava.
- Custo quase zero: DynamoDB on-demand e sem endpoint na VPC.
- A projeção tem consistência eventual. Um cliente recém-cadastrado consegue gerar o token alguns segundos depois. Um cliente desativado perde o acesso no próximo login, mas os tokens já emitidos valem até expirar (1 hora).
- Se a fila parar, a Lambda continua autenticando com a última versão da projeção, e o alerta de DLQ avisa a equipe.
