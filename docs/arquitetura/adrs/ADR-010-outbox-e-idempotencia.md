# ADR-010: Outbox e consumidores idempotentes

- **Status:** Aceita
- **Data:** 2026-12

## Contexto

Na saga, um serviço precisa mudar o próprio estado e enviar uma mensagem. Se ele gravar no banco e cair antes de enviar, a saga trava. Se enviar e cair antes de gravar, os outros serviços agem sobre algo que não aconteceu. Além disso, o SQS standard entrega cada mensagem pelo menos uma vez, então duplicatas vão acontecer.

## Decisão

- **Transactional outbox** nos três serviços. A mensagem de saída é gravada na mesma transação da mudança de estado: tabela `outbox` no PostgreSQL, ou item na tabela `mensagens` do DynamoDB dentro da mesma `TransactWriteItems`. Um publicador agendado envia as pendentes e marca como enviadas.
- **Consumidor idempotente**. O `messageId` é registrado na mesma transação do efeito, e uma mensagem repetida é descartada.
- **Checagem de passo no orquestrador**. Uma resposta que não corresponde ao passo atual da saga é registrada e ignorada.
- **Chave de idempotência no Mercado Pago**. O `messageId` do comando é enviado em `X-Idempotency-Key`.

## Consequências

- Nenhuma mensagem se perde entre o banco e a fila, e nenhuma duplicata gera efeito duas vezes.
- A entrega fica com até 1 segundo de atraso, o intervalo do publicador.
- Duas tabelas a mais por serviço (`outbox` e `mensagem_processada`), com limpeza periódica: as linhas enviadas ou processadas são apagadas depois de 7 dias.
- O código de envio e de consumo é o mesmo nos três serviços. Ele é copiado entre os repositórios, e não compartilhado como biblioteca, para não acoplar os ciclos de release.
