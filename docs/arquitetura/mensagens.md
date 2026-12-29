# Mensagens

Os serviços trocam mensagens pelo Amazon SQS. Na saga, o OS Service envia **comandos** para a fila do serviço que deve agir, e esse serviço envia a **resposta** para a fila do orquestrador. A escolha do SQS está na [RFC-005](rfcs/RFC-005-mensageria.md).

## Filas

Todas as filas são do tipo standard, com DLQ e `maxReceiveCount` 5. Todas são criadas pelo repositório `g52-infra-sqs-tech-challenge`, que sobe antes dos serviços. Assim as filas e as DLQs ficam num lugar só, e destruir um serviço não apaga mensagens que outro ainda vai enviar.

| Fila | Consumidor | Produtores | Conteúdo |
|---|---|---|---|
| `g52-os-saga-replies-{env}` | OS Service | Billing e Execution | Respostas da saga |
| `g52-billing-commands-{env}` | Billing | OS Service | Comandos e compensações de orçamento, cobrança e nota fiscal |
| `g52-execution-commands-{env}` | Execution | OS Service | Comandos e compensações de diagnóstico, estoque e execução |
| `g52-auth-clientes-{env}` | Lambda de autenticação | OS Service | Eventos de cadastro do cliente, para a projeção da Lambda |

Cada fila tem a sua `-dlq`. O acesso é por IRSA: a role de cada service account só pode consumir a própria fila e enviar para as filas de que precisa. O Terraform de cada serviço monta essas permissões pelo nome das filas, sem depender do state do repositório das filas.

## Envelope

Toda mensagem tem o mesmo envelope em JSON. Os campos de rastreio também vão como atributos da mensagem SQS, para o consumidor ler sem abrir o corpo.

```json
{
  "messageId": "6f1c2a1e-3b0d-4a8e-9a57-1d0c3f0e8b21",
  "type": "ReservarItens",
  "sagaId": "c0a8e9f2-5d4b-4f3a-8f62-7b9a0d1e2c3f",
  "osId": 1042,
  "correlationId": "b7e3c1d0-0a7f-4c2e-9d5b-3e6f8a1b2c4d",
  "occurredAt": "2026-12-02T14:03:22.418Z",
  "producer": "os-service",
  "payload": {}
}
```

| Atributo SQS | Uso |
|---|---|
| `type` | Roteia para o handler certo |
| `correlationId` | Mesmo valor do header `x-correlationid` da requisição que iniciou a saga; vai para o MDC e para os logs |
| `sagaId` | Filtra no New Relic todas as mensagens de uma OS |
| `newrelic` | Cabeçalho de distributed tracing, para o trace continuar no consumidor |

## Catálogo

### Para o Execution (`execution-commands`)

| Comando | Payload | Respostas |
|---|---|---|
| `IniciarDiagnostico` | `veiculo` (placa, modeloId, modelo, ano), `observacoes` | `DiagnosticoIniciado` |
| `ReservarItens` | `servicos` aprovados (ids) | `ItensReservados` ou `AquisicaoNecessaria` |
| `LiberarParaExecucao` | nenhum | `ExecucaoEnfileirada` |
| `EncerrarDiagnostico` (compensação) | `motivo` | `DiagnosticoEncerrado` |
| `LiberarReservas` (compensação) | `motivo` | `ReservasLiberadas` |
| `CancelarExecucao` (compensação) | `motivo` | `ExecucaoCancelada` |

Respostas iniciadas pelo mecânico ou por compras, sem comando antes: `DiagnosticoConcluido` (itens com sku, tipo, quantidade e preço unitário, horas técnicas por serviço), `ExecucaoIniciada`, `ExecucaoFinalizada` e `AquisicaoRecusada`.

### Para o Billing (`billing-commands`)

| Comando | Payload | Respostas |
|---|---|---|
| `GerarOrcamento` | `cliente` (nome, e-mail, documento), `veiculo` (placa, modelo, ano), `servicos` e `precoHora` repassados do `DiagnosticoConcluido` | `OrcamentoGerado` (total e serviços) |
| `CriarCobranca` | `valor` (sem ele, o total aprovado) | `CobrancaCriada` (link de pagamento) ou `CobrancaFalhou`. Repetido, devolve o link atual ou renova o vencido |
| `EmitirNotaFiscal` | nenhum | `NotaFiscalEmitida` |
| `CancelarOrcamento` (compensação) | `motivo` | `OrcamentoCancelado` |
| `CancelarCobranca` (fora da saga atual) | `motivo` | `CobrancaCancelada`, ou `PagamentoEstornado` se o pagamento já tinha sido aprovado |
| `EstornarPagamento` (fora da saga atual) | `motivo` | `PagamentoEstornado` |

Respostas iniciadas pelo cliente ou pelo Mercado Pago: `OrcamentoAprovado` (serviços aprovados e valor), `OrcamentoRecusado`, `PagamentoConfirmado` e `PagamentoRecusado`. O `PagamentoRecusado` só entra no histórico da saga, porque o cliente pode tentar de novo no mesmo link.

`CancelarCobranca` e `EstornarPagamento` eram compensações de quando o cliente pagava antes da execução. O Billing ainda os aceita, mas a saga não os envia, porque a cobrança só existe depois do ponto sem volta ([saga.md](saga.md)).

### Para a Lambda de autenticação (`auth-clientes`)

| Evento | Payload |
|---|---|
| `ClienteAtualizado` | `clienteId`, `documento`, `tipoDocumento`, `ativo` |
| `ClienteRemovido` | `clienteId`, `documento` |

O OS Service publica um desses eventos a cada criação, alteração ou remoção de cliente. A Lambda grava na tabela DynamoDB `g52-clientes-auth-{env}`, que é a única fonte que ela consulta no `POST /auth`. A [ADR-011](adrs/ADR-011-projecao-de-clientes-na-lambda.md) explica o motivo.

## Garantias

### Outbox

O serviço grava a mudança de estado e a mensagem de saída na mesma transação local. Um publicador lê a outbox e envia para o SQS. Assim, ou acontecem as duas coisas, ou nenhuma.

- No OS e no Billing, a outbox é uma tabela PostgreSQL. O publicador roda a cada segundo com `SELECT ... FOR UPDATE SKIP LOCKED`, então várias réplicas não enviam a mesma linha.
- No Execution, a mensagem entra na tabela `mensagens` na mesma `TransactWriteItems` da mudança de estado, e o publicador lê pelo índice de pendentes.

### Idempotência

O SQS standard entrega pelo menos uma vez. Uma mensagem pode chegar repetida, e o consumidor precisa tolerar isso.

- Antes de processar, o consumidor registra o `messageId` (tabela `mensagem_processada` no PostgreSQL, ou um `PutItem` condicional na tabela `mensagens` do DynamoDB) na mesma transação do efeito. Se já existir, descarta e confirma a mensagem.
- O orquestrador ignora respostas que não combinam com o passo atual da saga. Por exemplo, um `ItensReservados` repetido depois que a execução já foi liberada.
- Na cobrança, a chave de idempotência do Mercado Pago (`X-Idempotency-Key`) é o `messageId` do comando, então um reenvio não gera duas cobranças.

### Ordem

As filas standard não garantem ordem, mas a saga não depende disso. O orquestrador tem um só comando pendente por saga, e as compensações saem uma por vez. Respostas fora de ordem são descartadas pela checagem de passo.

### Falhas

| Situação | Comportamento |
|---|---|
| Erro técnico no consumidor | A mensagem não é confirmada e volta depois do visibility timeout (30 s) |
| 5 recebimentos sem sucesso | A mensagem vai para a DLQ, e um alerta no New Relic avisa |
| Erro de negócio num passo | O serviço responde com a mensagem de falha (por exemplo, `AquisicaoRecusada`), e o orquestrador compensa. Depois do serviço pronto, ele tenta a cobrança de novo |
| Serviço fora do ar | As mensagens esperam na fila; nada se perde enquanto o serviço volta |
