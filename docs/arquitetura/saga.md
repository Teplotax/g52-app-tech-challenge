# Saga da ordem de serviço

A ordem de serviço atravessa os três serviços: diagnóstico e estoque no Execution, orçamento e pagamento no Billing, e o ciclo de vida no OS Service. Não existe transação de banco que cubra os três. Por isso o fluxo é uma saga: cada passo é uma transação local, e um passo que falha dispara as compensações dos passos já feitos, na ordem inversa.

A saga é **orquestrada**. O OS Service guarda o estado de cada saga, envia os comandos e decide o próximo passo pelas respostas. A justificativa e as alternativas estão na [RFC-004](rfcs/RFC-004-estrategia-da-saga.md).

## Passos

| # | Comando do orquestrador | Serviço | Resposta de sucesso | Status da OS | Compensação |
|---|---|---|---|---|---|
| 1 | `IniciarDiagnostico` | Execution | `DiagnosticoIniciado` | EM_DIAGNOSTICO | `EncerrarDiagnostico` |
| 2 | (mecânico registra o diagnóstico) | Execution | `DiagnosticoConcluido` | EM_DIAGNOSTICO | |
| 3 | `GerarOrcamento` | Billing | `OrcamentoGerado` | AGUARDANDO_APROVACAO | `CancelarOrcamento` |
| 4 | (cliente aprova ou recusa) | Billing | `OrcamentoAprovado` | | |
| 5 | `ReservarItens` | Execution | `ItensReservados` ou `AquisicaoNecessaria` | AGUARDANDO_AQUISICAO, quando falta peça | `LiberarReservas` |
| 6 | `CriarCobranca` | Billing | `CobrancaCriada` | AGUARDANDO_PAGAMENTO | `CancelarCobranca` ou `EstornarPagamento` |
| 7 | (cliente paga no Mercado Pago) | Billing | `PagamentoConfirmado` | APROVADA | |
| 8 | `LiberarParaExecucao` | Execution | `ExecucaoEnfileirada` | APROVADA | `CancelarExecucao` |
| 9 | (mecânico inicia) | Execution | `ExecucaoIniciada` | EM_EXECUCAO | |
| 10 | (mecânico finaliza) | Execution | `ExecucaoFinalizada` | FINALIZADA | |

Com a OS finalizada, a saga termina como CONCLUIDA. A entrega do veículo é uma ação da equipe no OS Service. Ela leva a OS para ENTREGUE e envia `EmitirNotaFiscal` para o Billing. Esse comando é só reenviado em caso de falha, porque não há o que desfazer.

### Por que reservar antes de cobrar

A reserva vem antes da cobrança para o cliente nunca pagar por um serviço sem peça. Se a peça faltar, a OS espera a aquisição antes de gerar a cobrança. Se a cobrança falhar, basta liberar a reserva, sem estornar dinheiro. O estorno só acontece quando a equipe cancela uma OS já paga.

## Compensações

| Falha | Onde a saga estava | Compensações, nesta ordem | Status final |
|---|---|---|---|
| Cliente recusa o orçamento | Passo 4 | `CancelarOrcamento`, `EncerrarDiagnostico` | CANCELADA |
| Prazo de aprovação vencido | Passo 4 | `CancelarOrcamento`, `EncerrarDiagnostico` | CANCELADA |
| Compras recusa a aquisição ou o prazo vence | Passo 5 | `LiberarReservas`, `CancelarOrcamento`, `EncerrarDiagnostico` | CANCELADA |
| Pagamento recusado ou prazo vencido | Passo 7 | `CancelarCobranca`, `LiberarReservas`, `CancelarOrcamento`, `EncerrarDiagnostico` | CANCELADA |
| Falha técnica ao criar a cobrança, depois das tentativas | Passo 6 | `LiberarReservas`, `CancelarOrcamento`, `EncerrarDiagnostico` | CANCELADA |
| Equipe cancela antes do pagamento | Passos 1 a 7 | As compensações dos passos já concluídos, em ordem inversa | CANCELADA |
| Equipe cancela depois do pagamento | Passos 8 a 9 | `CancelarExecucao`, `EstornarPagamento`, `LiberarReservas`, `CancelarOrcamento` | CANCELADA, depois DEVOLVIDO na entrega |

Regras:

- O orquestrador envia uma compensação por vez e espera a confirmação antes da próxima. Assim o estado da saga sempre diz o que já foi desfeito.
- Toda compensação é idempotente. Liberar uma reserva que não existe, ou cancelar um orçamento já cancelado, responde sucesso sem fazer nada.
- Uma compensação nunca falha por regra de negócio, só por erro técnico. Nesse caso, a mensagem volta para a fila e é tentada de novo.
- Depois de 5 tentativas, a mensagem vai para a DLQ e a saga fica em FALHA_COMPENSACAO. Um alerta no New Relic avisa a equipe, e a mensagem é reprocessada pelo redrive da DLQ depois da correção.
- **Corrida entre pagamento e cancelamento.** Se a confirmação do Mercado Pago chegar depois que a compensação começou, o Billing estorna o pagamento ao receber o `CancelarCobranca`. O cliente nunca fica cobrado por uma OS cancelada.
- Ações tardias são rejeitadas. Uma aprovação de orçamento cancelado, por exemplo, recebe 409.
- O cancelamento pela equipe responde 202 enquanto a saga compensa. A OS só fica CANCELADA depois da última confirmação, e um novo pedido de cancelamento nesse meio tempo recebe 409.
- Na falha técnica ao criar a cobrança, a cobrança não chegou a existir, então `CancelarCobranca` não entra na lista.

## Prazos

Um agendador no OS Service verifica a cada minuto as sagas com prazo vencido e inicia a compensação. Ele usa `SELECT ... FOR UPDATE SKIP LOCKED`, então duas réplicas não tratam a mesma saga.

| Espera | Prazo padrão | Variável |
|---|---|---|
| Aprovação do orçamento | 72 horas | `SAGA_PRAZO_APROVACAO` |
| Aquisição de peças | 5 dias | `SAGA_PRAZO_AQUISICAO` |
| Pagamento | 24 horas | `SAGA_PRAZO_PAGAMENTO` |
| Confirmação de cada compensação | 30 minutos | `SAGA_PRAZO_COMPENSACAO` |

Em dev e hom os prazos são de 15 minutos (10 para a compensação), para a demonstração.

Compensação sem confirmação no prazo deixa a saga em FALHA_COMPENSACAO, e o agendador para de olhar para ela. Se a confirmação chegar depois, pelo redrive da DLQ, a saga volta para COMPENSANDO e segue com a próxima compensação.

## Estado da saga

O estado da saga é separado do status da OS. O status é o que o cliente vê, e a saga é o controle interno do orquestrador.

| Estado | Significado |
|---|---|
| EM_ANDAMENTO | Executando os passos |
| COMPENSANDO | Desfazendo os passos concluídos |
| CONCLUIDA | OS finalizada |
| COMPENSADA | Todas as compensações confirmadas, OS cancelada |
| FALHA_COMPENSACAO | Uma compensação foi para a DLQ e precisa de intervenção |

Tabelas no banco do OS Service:

| Tabela | Colunas principais |
|---|---|
| `saga` | `id`, `os_id`, `estado`, `passo_atual`, `prazo`, `compensacoes_pendentes`, `motivo` (vai em cada comando de compensação), `criado_em`, `atualizado_em`, `versao` (lock otimista) |
| `saga_evento` | `saga_id`, `tipo` (COMANDO, RESPOSTA ou COMPENSACAO), `mensagem`, `message_id`, `payload`, `ocorrido_em` |

A rota `GET /ordensDeServico/{id}/saga` devolve esse histórico, que aparece no vídeo de demonstração.

## Status da OS

O status AGUARDANDO_PAGAMENTO é novo na Fase 4. Os outros vêm da Fase 3.

```mermaid
stateDiagram-v2
    [*] --> RECEBIDA
    RECEBIDA --> EM_DIAGNOSTICO
    EM_DIAGNOSTICO --> AGUARDANDO_APROVACAO
    AGUARDANDO_APROVACAO --> AGUARDANDO_AQUISICAO: falta peça
    AGUARDANDO_APROVACAO --> AGUARDANDO_PAGAMENTO: itens reservados
    AGUARDANDO_AQUISICAO --> AGUARDANDO_PAGAMENTO: aquisição confirmada
    AGUARDANDO_PAGAMENTO --> APROVADA: pagamento confirmado
    APROVADA --> EM_EXECUCAO
    EM_EXECUCAO --> FINALIZADA
    FINALIZADA --> ENTREGUE
    ENTREGUE --> [*]

    RECEBIDA --> CANCELADA
    EM_DIAGNOSTICO --> CANCELADA
    AGUARDANDO_APROVACAO --> CANCELADA
    AGUARDANDO_AQUISICAO --> CANCELADA
    AGUARDANDO_PAGAMENTO --> CANCELADA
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
    OS-)BI: CriarCobranca (valor aprovado)
    BI->>MP: cria preferência (external_reference = osId)
    BI-)OS: CobrancaCriada (link de pagamento)
    OS->>OS: AGUARDANDO_PAGAMENTO, prazo de pagamento
    C->>MP: paga
    MP->>BI: POST /webhooks/mercadopago
    BI->>MP: GET /v1/payments/{id} (confirma o status)
    BI-)OS: PagamentoConfirmado
    OS->>OS: APROVADA
    OS-)EX: LiberarParaExecucao
    EX-)OS: ExecucaoEnfileirada
    E->>EX: POST /execucoes/{osId}/iniciar
    EX-)OS: ExecucaoIniciada
    OS->>OS: EM_EXECUCAO
    E->>EX: POST /execucoes/{osId}/finalizar
    EX->>EX: baixa do estoque reservado
    EX-)OS: ExecucaoFinalizada
    OS->>OS: FINALIZADA e saga CONCLUIDA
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
        OS->>OS: segue para CriarCobranca
    else compras recusa ou o prazo vence
        OS->>OS: saga COMPENSANDO
        OS-)EX: LiberarReservas
        EX-)OS: ReservasLiberadas
        Note over OS: depois CancelarOrcamento e EncerrarDiagnostico
        OS->>OS: CANCELADA e saga COMPENSADA
    end
```

### Pagamento recusado

```mermaid
sequenceDiagram
    autonumber
    participant OS as OS Service
    participant EX as Execution
    participant BI as Billing
    participant MP as Mercado Pago

    MP->>BI: POST /webhooks/mercadopago
    BI->>MP: GET /v1/payments/{id}
    MP-->>BI: status rejected
    BI-)OS: PagamentoRecusado
    OS->>OS: saga COMPENSANDO
    OS-)BI: CancelarCobranca
    BI->>BI: expira a preferência
    BI-)OS: CobrancaCancelada
    OS-)EX: LiberarReservas
    EX->>EX: devolve o saldo reservado
    EX-)OS: ReservasLiberadas
    OS-)BI: CancelarOrcamento
    BI-)OS: OrcamentoCancelado
    OS-)EX: EncerrarDiagnostico
    EX-)OS: DiagnosticoEncerrado
    OS->>OS: CANCELADA e saga COMPENSADA
```

### Cancelamento depois do pagamento

```mermaid
sequenceDiagram
    autonumber
    actor E as Equipe
    participant OS as OS Service
    participant EX as Execution
    participant BI as Billing
    participant MP as Mercado Pago

    E->>OS: POST /ordensDeServico/{id}/cancelar
    OS->>OS: saga COMPENSANDO
    OS-)EX: CancelarExecucao
    EX->>EX: tira da fila
    EX-)OS: ExecucaoCancelada
    OS-)BI: EstornarPagamento
    BI->>MP: POST /v1/payments/{id}/refunds
    BI-)OS: PagamentoEstornado
    OS-)EX: LiberarReservas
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
    participant Q as billing-commands
    participant BI as Billing
    participant DLQ as billing-commands-dlq
    participant NR as New Relic

    OS-)Q: EstornarPagamento
    loop até 5 recebimentos
        Q->>BI: entrega a mensagem
        BI->>BI: erro no Mercado Pago, não confirma a mensagem
    end
    Q->>DLQ: move a mensagem
    NR->>NR: alerta de mensagem na DLQ
    OS->>OS: prazo da compensação vence e a saga fica FALHA_COMPENSACAO
    Note over DLQ,BI: depois da correção, o redrive devolve a mensagem para a fila<br/>e a saga continua de onde parou
```
