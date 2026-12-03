# ADR-008: Banco por serviço: PostgreSQL e DynamoDB

- **Status:** Aceita
- **Data:** 2026-12

## Contexto

Cada microsserviço precisa do seu banco, e nenhum serviço pode acessar o banco de outro. O enunciado exige pelo menos um banco relacional e um não relacional.

## Decisão

| Serviço | Banco | Motivo |
|---|---|---|
| OS Service | RDS PostgreSQL (a instância da Fase 3, `g52-infra-rds-tech-challenge`) | Os dados já estão lá; cliente, veículo e OS são relacionais; a saga precisa de transação junto com o status da OS |
| Billing Service | RDS PostgreSQL próprio, criado pelo Terraform do repositório do serviço | Dinheiro exige transação, constraints e relatórios; o estorno precisa ser consistente com o pagamento |
| Execution Service | DynamoDB on-demand | O catálogo é lido por chave e por índice (tipo de peça, modelo), com documentos de formato variado; a reserva de várias peças cabe numa `TransactWriteItems` com condição; a fila de execução é um índice por status; não custa nada parado |

O Billing tem uma instância RDS separada, e não só outro database na instância do OS, para que nenhum serviço dependa da infraestrutura de outro. Destruir ou escalar um banco não afeta o outro serviço.

## Consequências

- Duas instâncias RDS por ambiente. O custo extra é de uma `db.t4g.micro` (cerca de US$ 12 por mês). Ele só pesa no hom, porque dev e prod são destruídos quando não estão em uso.
- No Execution, a modelagem é por padrão de acesso, e não por entidade. As tabelas e os índices estão em [microsservicos.md](../microsservicos.md#tabelas-dynamodb).
- Sem JOIN entre serviços: tudo que um serviço precisa de outro chega como cópia nas mensagens.
- Os testes usam Testcontainers com PostgreSQL e LocalStack com DynamoDB.
