# Arquitetura do G52 Tech Challenge (Fase 4)

Na Fase 4, a oficina passa a operar com várias filiais e a aplicação é dividida em três microsserviços. Cada um tem repositório, infraestrutura e banco próprios. A ordem de serviço atravessa os três serviços em uma saga orquestrada, com compensação quando alguma etapa falha.

| Documento | Conteúdo |
|---|---|
| [Diagrama geral](#diagrama-geral) | Serviços, bancos, filas, Gateway e observabilidade (abaixo) |
| [Microsserviços](microsservicos.md) | Responsabilidades, donos dos dados, APIs e origem de cada parte no monolito |
| [Saga da ordem de serviço](saga.md) | Estados, passos, compensações, timeouts e diagramas de sequência |
| [Mensagens](mensagens.md) | Filas, envelope, catálogo de comandos e respostas, idempotência, outbox e DLQ |
| [RFCs](rfcs/) | Propostas discutidas: nuvem, banco, autenticação, estratégia da saga e mensageria |
| [ADRs](adrs/) | Decisões vigentes da Fase 3 e da Fase 4 |
| [Arquitetura da Fase 3](fase-3.md) | Monolito entregue na fase anterior, mantido como histórico |

## Visão geral

- **OS Service**: dono do cliente, do veículo e da ordem de serviço, e orquestrador da saga. Usa PostgreSQL.
- **Billing Service**: gera o orçamento, recebe a aprovação do cliente e cobra pelo Mercado Pago. Usa PostgreSQL.
- **Execution Service**: dono do catálogo, do estoque e da fila de execução da oficina. Usa DynamoDB.
- Entre os serviços, a comunicação é assíncrona: o orquestrador envia comandos para a fila de cada serviço e recebe as respostas na própria fila (Amazon SQS). Nenhum serviço lê o banco de outro. O que um serviço precisa saber do outro chega no corpo das mensagens.
- O cliente e a equipe usam REST síncrono pelo **API Gateway**, que valida o JWT com o **Lambda Authorizer** e encaminha cada rota para o serviço dono.
- A **Lambda de autenticação** deixa de ler o banco do OS Service. Ela consulta uma projeção própria de clientes em DynamoDB, alimentada por eventos do OS Service.
- Os três serviços rodam no mesmo cluster **EKS**, cada um no seu namespace, atrás de um único ALB.
- A observabilidade continua no **New Relic**, agora com trace distribuído atravessando as filas.

## Diagrama geral

```mermaid
flowchart LR
    cliente(["Cliente<br/>(token por CPF)"])
    equipe(["Equipe da oficina<br/>(client_credentials)"])
    mp(["Mercado Pago"])

    subgraph aws["AWS us-east-1"]
        subgraph apigw["API Gateway REST api-g52-tech-challenge-v1<br/>stages dev, hom e prod"]
            rotasAuth["/auth e /auth/token"]
            rotasApi["Rotas da API"]
            webhook["/webhooks/mercadopago<br/>(sem authorizer)"]
        end

        authz["Lambda Authorizer"]
        auth["Lambda de autenticação"]
        projecao[("DynamoDB<br/>clientes-auth")]

        subgraph eks["EKS eks-tech-challenge-{env}"]
            alb["ALB único<br/>(IngressGroup)"]
            subgraph nsOs["namespace os"]
                os["OS Service<br/>orquestrador da saga"]
            end
            subgraph nsBilling["namespace billing"]
                billing["Billing Service"]
            end
            subgraph nsExec["namespace execution"]
                exec["Execution Service"]
            end
            mailpit["MailPit (SMTP)"]
        end

        subgraph filas["Amazon SQS (cada fila com DLQ)"]
            qOs[["os-saga-replies"]]
            qBilling[["billing-commands"]]
            qExec[["execution-commands"]]
            qAuth[["auth-clientes"]]
        end

        rdsOs[("RDS PostgreSQL<br/>OS")]
        rdsBilling[("RDS PostgreSQL<br/>Billing")]
        ddbExec[("DynamoDB<br/>catálogo, estoque e execução")]
    end

    nr["New Relic<br/>APM, traces, logs,<br/>dashboards e alertas"]

    cliente --> apigw
    equipe --> apigw
    rotasAuth --> auth
    rotasApi -- "valida JWT e role" --> authz
    rotasApi --> alb
    webhook --> alb
    alb --> os
    alb --> billing
    alb --> exec

    os --> rdsOs
    billing --> rdsBilling
    exec --> ddbExec
    auth --> projecao

    os -- comandos --> qBilling
    os -- comandos --> qExec
    os -- "eventos de cliente" --> qAuth
    billing -- respostas --> qOs
    exec -- respostas --> qOs
    qBilling --> billing
    qExec --> exec
    qOs --> os
    qAuth --> auth

    billing -- "cobrança, consulta e estorno" --> mp
    mp -- "notificação de pagamento" --> webhook
    billing -- "orçamento e nota fiscal" --> mailpit
    exec -- "pedido de aquisição" --> mailpit

    os -.-> nr
    billing -.-> nr
    exec -.-> nr
```

## Repositórios

| Componente | Repositório | Responsabilidade |
|---|---|---|
| OS Service | `g52-os-service-tech-challenge` | Clientes, veículos, marcas e modelos, ordens de serviço, histórico e orquestração da saga |
| Billing Service | `g52-billing-service-tech-challenge` | Orçamento, aprovação, cobrança, estorno e nota fiscal, com banco PostgreSQL próprio |
| Execution Service | `g52-execution-service-tech-challenge` | Catálogo, estoque, reservas, diagnóstico e fila de execução, com tabelas DynamoDB próprias |
| Banco do OS Service | `g52-infra-rds-tech-challenge` | RDS PostgreSQL que já existia na Fase 3, agora exclusivo do OS Service |
| Filas | `g52-infra-sqs-tech-challenge` | As 4 filas SQS (comandos, respostas da saga e cadastro para a Lambda), cada uma com DLQ |
| Cluster Kubernetes | `g52-infra-eks-tech-challenge` | EKS, AWS Load Balancer Controller (ALB compartilhado), New Relic (dashboards e alertas) |
| API Gateway | `g52-infra-gateway-tech-challenge` | REST API única, compartilhada pelos três ambientes |
| Contrato OpenAPI | `g52-api-tech-challenge-v1-ext` | Rotas de cada serviço, webhook e stage variables |
| Autenticação | `g52-lambda-tech-challenge` | Emissão e validação dos JWT, e projeção de clientes |
| Documentação da API | `doc-api-g52-tech-challenge-v1` | Swagger publicado no GitHub Pages |
| Monolito da Fase 3 | `g52-app-tech-challenge` | Origem do código dos três serviços; desativado na H11 |
