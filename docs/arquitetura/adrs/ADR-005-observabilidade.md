# ADR-005: Observabilidade com New Relic

- **Status:** Aceita, revista na Fase 4 (ver o fim do documento)
- **Data:** 2026-10

## Contexto

O enunciado pede Datadog ou New Relic com latência das APIs, CPU e memória do Kubernetes, healthcheck e uptime, alertas para falhas no processamento de OS, logs JSON com correlação e dashboards de volume diário de OS, tempo médio por status e erros de integração.

## Decisão

**New Relic, no plano gratuito** (100 GB/mês de ingestão, 1 usuário completo). O Datadog não tem plano gratuito que cubra APM, logs e Kubernetes juntos.

| Sinal | Como é coletado |
|---|---|
| APM, latência e traces | Java agent 9.5.0 na imagem da app, com nomes de transação por rota Spring |
| Logs | Logs JSON (formato ECS) no stdout, encaminhados pelo agente com `correlationId`, `trace.id` e `span.id` |
| Kubernetes | `nri-bundle` (Helm) em modo *low data*: CPU e memória de pods e nós, eventos |
| Lambda, API Gateway, RDS | Integração AWS por API polling, com a role `newrelic-aws-integration` (sem agente, sem custo de rede) |
| Negócio | Eventos customizados `OrdemStatusAlterado` (status, anterior, duração no status anterior) e `IntegracaoFalha` (EMAIL/PDF) |
| Uptime | Monitor Synthetics ping em `/<env>/health` pelo Gateway |

Dashboards, alertas e monitor são **Terraform** no repositório do EKS (provider `newrelic`), um conjunto por ambiente:

- Dashboard com 4 páginas: ordens de serviço (volume diário, tempo médio em Diagnóstico, Execução e Finalização, erros de integração), APIs e app, rotas e Kubernetes.
- Política de alertas com 6 condições NRQL: falha no processamento de OS (5xx em `/ordensDeServico`), falha de integração (e-mail/PDF), erros na Lambda de autenticação, latência p95 acima de 2s, taxa de erro acima de 5% e app fora do ar (healthcheck).

## Consequências

- Sem custo nos limites do plano gratuito. O modo *low data* do `nri-bundle` e a ingestão de logs só da app mantêm o volume baixo.
- O tempo por status sai direto do evento `OrdemStatusAlterado` (atributo de duração), sem consulta ao banco.
- Observabilidade versionada e reproduzível: recriar um ambiente recria o dashboard e os alertas.
- Exige dois segredos por ambiente: `NEW_RELIC_LICENSE_KEY` (ingestão) e `NEW_RELIC_API_KEY` (User key, para o Terraform). Sem a User key, o Terraform pula os recursos do New Relic.
- Localmente, o agente fica desligado (`NEW_RELIC_AGENT_ENABLED=false`).

## Revisão na Fase 4

Com três serviços e a saga por SQS, uma OS não cabe mais em uma requisição. O que mudou:

- **Trace pelas filas.** O envio para o SQS é feito pelo publicador da outbox, fora da transação que gerou a mensagem, então o agente sozinho perderia o trace. O cabeçalho `newrelic` é gravado na outbox junto com a mensagem, vai como atributo no SQS, e o consumidor continua o trace. Quando a saga espera uma pessoa (aprovação, compra, mecânico, pagamento), a ação dela começa outro trace, e o `sagaId` junta todos.
- **Logs e transações** levam `correlationId`, `sagaId` e `osId` nos três serviços.
- **Eventos de negócio**, além do `OrdemStatusAlterado`:

| Evento | Serviço | Conteúdo |
|---|---|---|
| `SagaAvancou` | OS | Passo e estado antes e depois, causa, motivo da compensação e segundos no passo |
| `FilaDlq` | OS | Quantidade de mensagens em cada DLQ, lida no SQS a cada minuto |
| `MensagemFalhou` | Todos | Tipo da mensagem, tentativa e erro |
| `PagamentoAtualizado` | Billing | Cobrado, aprovado, recusado ou estornado, com o valor |
| `IntegracaoFalha` | Billing e Execution | E-mail e Mercado Pago, só com a classe do erro, para não levar dado do cliente |

- **Dashboard** com uma página da saga: funil, compensações, tempo por passo, falhas, DLQs e pagamentos.
- **Alertas** novos: mensagem na DLQ, compensação que falhou, taxa de compensação acima de 30% em uma hora e falha no webhook do Mercado Pago. Com poucas OS por hora, uma compensação já passa dos 30%.
