# RFC-004: Estratégia da saga

- **Status:** Aceita
- **Autores:** Grupo 52
- **Data:** 2026-12

## Contexto

Na Fase 4 a ordem de serviço passa por três microsserviços, cada um com o seu banco. Abrir a OS, diagnosticar, orçar, aprovar, reservar peças, executar e cobrar são transações locais em serviços diferentes. Não há transação distribuída (2PC): o DynamoDB e o Mercado Pago nem participariam dela. O enunciado pede o Saga Pattern com rollback por compensação, e que a escolha entre orquestração e coreografia seja justificada.

O fluxo tem particularidades que pesam na escolha:

- São 10 passos, com 3 esperas longas por pessoas (aprovação do cliente, aquisição de peças, pagamento), e cada espera tem prazo.
- Há vários caminhos de compensação, que dependem de onde a saga parou, e um ponto sem volta (o serviço finalizado), depois do qual a saga só anda para a frente (ver [saga.md](../saga.md)).
- O cancelamento pode vir da equipe a qualquer momento até o serviço ser finalizado.
- A OS já tinha uma máquina de estados centralizada no monolito (`UpdateOrdemStatusUseCase`).

## Proposta

**Saga orquestrada**, com o orquestrador dentro do OS Service:

1. O OS Service guarda o estado de cada saga (tabela `saga`) e o histórico de comandos, respostas e compensações (tabela `saga_evento`).
2. Cada passo é um comando para a fila do serviço que deve agir. O serviço responde na fila do orquestrador.
3. O orquestrador decide o próximo passo, ou a sequência de compensações, a partir do estado atual e da resposta.
4. Os prazos são controlados por um agendador no próprio orquestrador.

## Alternativas consideradas

| Alternativa | Prós | Contras |
|---|---|---|
| Coreografia (cada serviço reage a eventos dos outros) | Sem ponto central; serviços mais independentes; menos mensagens no caminho feliz | A lógica de compensação fica espalhada pelos três serviços; cada um precisa saber o que os outros já fizeram; os prazos não têm dono; ciclos de eventos são difíceis de enxergar e de testar; responder "em que passo está a OS 1042" exige juntar eventos de três lugares |
| Orquestrador em um serviço separado (Step Functions ou um quarto microsserviço) | Separa a orquestração do domínio da OS | Mais um componente para implantar e monitorar; o estado da saga e o status da OS ficariam em lugares diferentes e precisariam ser sincronizados; Step Functions custa por transição de estado e prende o fluxo à AWS |
| Orquestrador no OS Service (proposta) | Estado da saga e status da OS na mesma transação; um lugar para ler o fluxo inteiro; compensação e prazos centralizados; fácil de demonstrar | O OS Service conhece a sequência de passos dos outros serviços; é um ponto central, mitigado por réplicas e pelas filas, que seguram as mensagens enquanto ele estiver fora |

## Decisão

Saga orquestrada pelo OS Service, com comandos e respostas pelo SQS ([RFC-005](RFC-005-mensageria.md)).

O critério decisivo foi a quantidade de caminhos de compensação e de prazos. Na coreografia, cada um deles viraria uma regra espalhada em serviços diferentes. A recomendação vista em aula é a mesma: coreografia para fluxos curtos, com poucos participantes; orquestração quando o fluxo é longo, tem muitos desvios ou precisa de visibilidade do estado.

## Consequências

- O fluxo inteiro fica em uma classe do OS Service, e os testes BDD da saga ficam concentrados lá.
- Billing e Execution não conhecem a saga. Eles só executam comandos e respondem, o que mantém os dois simples e reaproveitáveis.
- A rota `GET /ordensDeServico/{id}/saga` mostra cada passo, e o New Relic mostra o trace atravessando os três serviços.
- Falta de isolamento (o "I" do ACID): entre um passo e outro, outros fluxos enxergam estados intermediários. As contramedidas adotadas:
  - **semantic lock**: os status AGUARDANDO_* e a reserva de estoque marcam o recurso como "em uso";
  - **reordenação dos passos**: a cobrança vem por último, depois do serviço pronto. O passo com efeito externo (dinheiro) fica depois do ponto sem volta e é repetível, então nenhuma compensação precisa de estorno;
  - **valores relidos**: o Billing cobra o valor aprovado que ele mesmo guardou, e não um valor vindo na mensagem do orquestrador.
- Se o OS Service cair, a saga para, mas nada se perde. Os comandos ficam na outbox, as respostas ficam na fila, e a saga continua quando o serviço volta.
