# Saga da ordem de serviço

A ordem de serviço atravessa os três serviços: diagnóstico e estoque no Execution, orçamento e pagamento no Billing, e o ciclo de vida no OS Service. Não existe transação de banco que cubra os três. Por isso o fluxo é uma saga: cada passo é uma transação local, e um passo que falha antes do fim do serviço dispara as compensações dos passos já feitos, na ordem inversa.

A saga é **orquestrada**. O OS Service guarda o estado de cada saga, envia os comandos e decide o próximo passo pelas respostas. A justificativa e as alternativas estão na [RFC-004](rfcs/RFC-004-estrategia-da-saga.md).

## Passos

| # | Comando do orquestrador | Serviço | Resposta de sucesso | Status da OS | Compensação |
|---|---|---|---|---|---|
| 1 | `IniciarDiagnostico` | Execution | `DiagnosticoIniciado` | EM_DIAGNOSTICO | `EncerrarDiagnostico` |
| 2 | (mecânico registra o diagnóstico) | Execution | `DiagnosticoConcluido` | EM_DIAGNOSTICO | |
| 3 | `GerarOrcamento` | Billing | `OrcamentoGerado` | AGUARDANDO_APROVACAO | `CancelarOrcamento` |
| 4 | (cliente aprova ou recusa) | Billing | `OrcamentoAprovado` | | |
| 5 | `ReservarItens` | Execution | `ItensReservados` ou `AquisicaoNecessaria` | AGUARDANDO_AQUISICAO, quando falta peça | `LiberarReservas` |
| 6 | `LiberarParaExecucao` | Execution | `ExecucaoEnfileirada` | APROVADA | `CancelarExecucao` |
| 7 | (mecânico inicia) | Execution | `ExecucaoIniciada` | EM_EXECUCAO | |
| 8 | (mecânico finaliza) | Execution | `ExecucaoFinalizada` | FINALIZADA | não tem, é o ponto sem volta |
| 9 | `CriarCobranca` | Billing | `CobrancaCriada` | AGUARDANDO_PAGAMENTO | não tem, tenta de novo |
| 10 | (cliente paga no Mercado Pago) | Billing | `PagamentoConfirmado` | PAGA | |

Com o pagamento confirmado, a saga termina como CONCLUIDA. A entrega do veículo é uma ação da equipe no OS Service, aceita só com a OS PAGA. Ela leva a OS para ENTREGUE e envia `EmitirNotaFiscal` para o Billing. Esse comando é só reenviado em caso de falha, porque não há o que desfazer.

### Por que cobrar depois da execução

É como a oficina trabalha: o cliente aprova o orçamento, o serviço é feito, e o veículo é entregue depois do pagamento. O veículo na oficina é a garantia.

O `ExecucaoFinalizada` é o **ponto sem volta** (pivot) da saga:

- **Antes dele**, todo passo é compensável. Nenhum dinheiro entrou, então desfazer é liberar estoque e cancelar documentos, sem estorno.
- **Depois dele**, as peças já foram usadas e não há o que desfazer. Os passos passam a ser repetíveis, e a saga só anda para a frente, até o pagamento.

A reserva vem antes da execução para o mecânico nunca começar um serviço sem peça.

## Compensações

| Falha | Onde a saga estava | Compensações, nesta ordem | Status final |
|---|---|---|---|
| Cliente recusa o orçamento | Passo 4 | `CancelarOrcamento`, `EncerrarDiagnostico` | CANCELADA |
| Prazo de aprovação vencido | Passo 4 | `CancelarOrcamento`, `EncerrarDiagnostico` | CANCELADA |
| Compras recusa a aquisição ou o prazo vence | Passo 5 | `LiberarReservas`, `CancelarOrcamento`, `EncerrarDiagnostico` | CANCELADA |
| Equipe cancela antes da liberação | Passos 1 a 5 | As compensações dos passos já concluídos, em ordem inversa | CANCELADA |
| Equipe cancela na fila ou durante a execução | Passos 6 e 7 | `CancelarExecucao`, `LiberarReservas`, `CancelarOrcamento` | CANCELADA, depois DEVOLVIDO na entrega |

Falhas depois do serviço pronto não cancelam a OS:

| Falha | O que a saga faz | Status da OS |
|---|---|---|
| Pagamento recusado | Registra no histórico. O link continua valendo, e o cliente tenta de novo | AGUARDANDO_PAGAMENTO |
| Prazo de pagamento vencido | Envia outro `CriarCobranca`, e o Billing renova o link | AGUARDANDO_PAGAMENTO |
| Falha técnica ao criar a cobrança, depois das tentativas | Espera e envia outro `CriarCobranca` | FINALIZADA |
| Equipe pede o cancelamento | Recusa com 422 | não muda |

Regras:

- O orquestrador envia uma compensação por vez e espera a confirmação antes da próxima. Assim o estado da saga sempre diz o que já foi desfeito.
- Toda compensação é idempotente. Liberar uma reserva que não existe, ou cancelar um orçamento já cancelado, responde sucesso sem fazer nada.
- Uma compensação nunca falha por regra de negócio, só por erro técnico. Nesse caso, a mensagem volta para a fila e é tentada de novo.
- Depois de 5 tentativas, a mensagem vai para a DLQ e a saga fica em FALHA_COMPENSACAO. Um alerta no New Relic avisa a equipe, e a mensagem é reprocessada pelo redrive da DLQ depois da correção.
- **O cliente nunca paga duas vezes.** Antes de renovar um link vencido, o Billing confere no Mercado Pago se ele já foi pago. Se dois pagamentos da mesma OS forem aprovados, o segundo é estornado.
- Ações tardias são rejeitadas. Uma aprovação de orçamento cancelado, por exemplo, recebe 409.
- O cancelamento pela equipe responde 202 enquanto a saga compensa. A OS só fica CANCELADA depois da última confirmação, e um novo pedido de cancelamento nesse meio tempo recebe 409.

## Prazos

Um agendador no OS Service verifica a cada minuto as sagas com prazo vencido. Na aprovação e na aquisição ele inicia a compensação; no pagamento, pede outra cobrança. Ele usa `SELECT ... FOR UPDATE SKIP LOCKED`, então duas réplicas não tratam a mesma saga.

| Espera | Prazo padrão | Variável |
|---|---|---|
| Aprovação do orçamento | 72 horas | `SAGA_PRAZO_APROVACAO` |
| Aquisição de peças | 5 dias | `SAGA_PRAZO_AQUISICAO` |
| Pagamento | 24 horas | `SAGA_PRAZO_PAGAMENTO` |
| Nova tentativa de cobrança | 10 minutos | `SAGA_PRAZO_NOVA_COBRANCA` |
| Confirmação de cada compensação | 30 minutos | `SAGA_PRAZO_COMPENSACAO` |

Em dev e hom, a aprovação e a aquisição têm 15 minutos e a compensação tem 10, para a demonstração.

Compensação sem confirmação no prazo deixa a saga em FALHA_COMPENSACAO, e o agendador para de olhar para ela. Se a confirmação chegar depois, pelo redrive da DLQ, a saga volta para COMPENSANDO e segue com a próxima compensação.

## Estado da saga

O estado da saga é separado do status da OS. O status é o que o cliente vê, e a saga é o controle interno do orquestrador.

| Estado | Significado |
|---|---|
| EM_ANDAMENTO | Executando os passos |
| COMPENSANDO | Desfazendo os passos concluídos |
| CONCLUIDA | OS paga |
| COMPENSADA | Todas as compensações confirmadas, OS cancelada |
| FALHA_COMPENSACAO | Uma compensação foi para a DLQ e precisa de intervenção |

Tabelas no banco do OS Service:

| Tabela | Colunas principais |
|---|---|
| `saga` | `id`, `os_id`, `estado`, `passo_atual`, `prazo`, `compensacoes_pendentes`, `motivo` (vai em cada comando de compensação), `criado_em`, `atualizado_em`, `versao` (lock otimista) |
| `saga_evento` | `saga_id`, `tipo` (COMANDO, RESPOSTA ou COMPENSACAO), `mensagem`, `message_id`, `payload`, `ocorrido_em` |

A rota `GET /ordensDeServico/{id}/saga` devolve esse histórico, que aparece no vídeo de demonstração.

## Status da OS

Os status AGUARDANDO_PAGAMENTO e PAGA são novos na Fase 4. Os outros vêm da Fase 3.

```mermaid
stateDiagram-v2
    [*] --> RECEBIDA
    RECEBIDA --> EM_DIAGNOSTICO
    EM_DIAGNOSTICO --> AGUARDANDO_APROVACAO
    AGUARDANDO_APROVACAO --> AGUARDANDO_AQUISICAO: falta peça
    AGUARDANDO_APROVACAO --> APROVADA: itens reservados
    AGUARDANDO_AQUISICAO --> APROVADA: aquisição confirmada
    APROVADA --> EM_EXECUCAO
    EM_EXECUCAO --> FINALIZADA
    FINALIZADA --> AGUARDANDO_PAGAMENTO: cobrança criada
    AGUARDANDO_PAGAMENTO --> PAGA: pagamento confirmado
    PAGA --> ENTREGUE
    ENTREGUE --> [*]

    RECEBIDA --> CANCELADA
    EM_DIAGNOSTICO --> CANCELADA
    AGUARDANDO_APROVACAO --> CANCELADA
    AGUARDANDO_AQUISICAO --> CANCELADA
    APROVADA --> CANCELADA
    EM_EXECUCAO --> CANCELADA
    CANCELADA --> DEVOLVIDO
    DEVOLVIDO --> [*]
```

## Sequências

### Caminho feliz

```mermaid
sequenceDiagram
    autonumber
    actor E as Equipe
    actor C as Cliente
    participant OS as OS Service
    participant EX as Execution
    participant BI as Billing
    participant MP as Mercado Pago

    E->>OS: POST /ordensDeServico
    OS->>OS: OS RECEBIDA e saga EM_ANDAMENTO (mesma transação, com outbox)
    OS-)EX: IniciarDiagnostico (modelo e ano do veículo)
    EX-)OS: DiagnosticoIniciado
    OS->>OS: EM_DIAGNOSTICO
    E->>EX: POST /execucoes/{osId}/diagnostico (serviços)
    EX->>EX: escolhe peças e insumos pelo catálogo e pelo modelo
    EX-)OS: DiagnosticoConcluido (itens com preço)
    OS-)BI: GerarOrcamento (cliente e itens)
    BI->>BI: orçamento, PDF e e-mail com o link de aprovação
    BI-)OS: OrcamentoGerado
    OS->>OS: AGUARDANDO_APROVACAO, prazo de aprovação
    C->>BI: POST /ordensDeServico/{id}/aprovar
    BI-)OS: OrcamentoAprovado (serviços aprovados e valor)
    OS-)EX: ReservarItens
    EX->>EX: TransactWriteItems com condição de saldo
    EX-)OS: ItensReservados
    OS->>OS: APROVADA
    OS-)EX: LiberarParaExecucao
    EX-)OS: ExecucaoEnfileirada
    E->>EX: POST /execucoes/{osId}/iniciar
    EX-)OS: ExecucaoIniciada
    OS->>OS: EM_EXECUCAO
    E->>EX: POST /execucoes/{osId}/finalizar
    EX->>EX: baixa do estoque reservado
    EX-)OS: ExecucaoFinalizada
    OS->>OS: FINALIZADA (ponto sem volta)
    OS-)BI: CriarCobranca (valor aprovado)
    BI->>MP: cria preferência (external_reference = osId)
    BI->>C: e-mail com o link de pagamento
    BI-)OS: CobrancaCriada (link de pagamento)
    OS->>OS: AGUARDANDO_PAGAMENTO, prazo de pagamento
    C->>MP: paga
    MP->>BI: POST /webhooks/mercadopago
    BI->>MP: GET /v1/payments/{id} (confirma o status)
    BI-)OS: PagamentoConfirmado
    OS->>OS: PAGA e saga CONCLUIDA
    E->>OS: POST /ordensDeServico/{id}/entregar
    OS-)BI: EmitirNotaFiscal
    OS->>OS: ENTREGUE
```

### Falta de peça

```mermaid
sequenceDiagram
    autonumber
    participant OS as OS Service
    participant EX as Execution
    actor CP as Compras

    OS-)EX: ReservarItens
    EX->>EX: saldo insuficiente em algum item, nada é reservado
    EX->>CP: e-mail com a lista de peças e o link de confirmação
    EX-)OS: AquisicaoNecessaria
    OS->>OS: AGUARDANDO_AQUISICAO, prazo de aquisição
    alt compras confirma
        CP->>EX: POST /aquisicao/{osId}?token=...
        EX->>EX: entrada no estoque e reserva
        EX-)OS: ItensReservados
        OS->>OS: segue para LiberarParaExecucao
    else compras recusa ou o prazo vence
        OS->>OS: saga COMPENSANDO
        OS-)EX: LiberarReservas
        EX-)OS: ReservasLiberadas
        Note over OS: depois CancelarOrcamento e EncerrarDiagnostico
        OS->>OS: CANCELADA e saga COMPENSADA
    end
```

### Pagamento recusado ou vencido

```mermaid
sequenceDiagram
    autonumber
    actor C as Cliente
    participant OS as OS Service
    participant BI as Billing
    participant MP as Mercado Pago

    C->>MP: paga com um cartão sem limite
    MP->>BI: POST /webhooks/mercadopago
    BI->>MP: GET /v1/payments/{id}
    MP-->>BI: status rejected
    BI-)OS: PagamentoRecusado
    OS->>OS: fica no histórico, a OS segue AGUARDANDO_PAGAMENTO
    alt cliente tenta de novo no mesmo link
        C->>MP: paga
        MP->>BI: POST /webhooks/mercadopago
        BI-)OS: PagamentoConfirmado
        OS->>OS: PAGA e saga CONCLUIDA
    else o prazo de pagamento vence
        OS-)BI: CriarCobranca
        BI->>MP: confere se o link antigo foi pago
        BI->>MP: cria outra preferência
        BI->>C: e-mail com o link novo
        BI-)OS: CobrancaCriada
        OS->>OS: novo prazo de pagamento
    end
```

### Cancelamento durante a execução

```mermaid
sequenceDiagram
    autonumber
    actor E as Equipe
    participant OS as OS Service
    participant EX as Execution
    participant BI as Billing

    E->>OS: POST /ordensDeServico/{id}/cancelar
    OS->>OS: saga COMPENSANDO
    OS-)EX: CancelarExecucao
    EX->>EX: tira da fila ou interrompe
    EX-)OS: ExecucaoCancelada
    OS-)EX: LiberarReservas
    EX->>EX: devolve o saldo reservado
    EX-)OS: ReservasLiberadas
    OS-)BI: CancelarOrcamento
    BI-)OS: OrcamentoCancelado
    OS->>OS: CANCELADA e saga COMPENSADA
    E->>OS: POST /ordensDeServico/{id}/entregar
    OS->>OS: DEVOLVIDO
```

### Falha na compensação

```mermaid
sequenceDiagram
    autonumber
    participant OS as OS Service
    participant Q as execution-commands
    participant EX as Execution
    participant DLQ as execution-commands-dlq
    participant NR as New Relic

    OS-)Q: LiberarReservas
    loop até 5 recebimentos
        Q->>EX: entrega a mensagem
        EX->>EX: erro no DynamoDB, não confirma a mensagem
    end
    Q->>DLQ: move a mensagem
    NR->>NR: alerta de mensagem na DLQ
    OS->>OS: prazo da compensação vence e a saga fica FALHA_COMPENSACAO
    Note over DLQ,EX: depois da correção, o redrive devolve a mensagem para a fila<br/>e a saga continua de onde parou
```
