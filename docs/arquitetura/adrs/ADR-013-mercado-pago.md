# ADR-013: Pagamento com Mercado Pago Checkout Pro

- **Status:** Aceita
- **Data:** 2026-12

## Contexto

O Billing Service precisa registrar e verificar pagamentos integrando com o Mercado Pago. O cliente paga com o serviço pronto, antes de retirar o veículo, de forma assíncrona, e a saga precisa saber o resultado.

## Decisão

- **Checkout Pro**: ao receber `CriarCobranca`, o Billing cria uma preferência com `external_reference` igual ao ID da OS, `notification_url` apontando para o webhook e uma data de expiração igual ao prazo de pagamento. O link vai para o cliente por e-mail e na resposta `CobrancaCriada`.
- **Webhook** `POST /webhooks/mercadopago`, exposto no Gateway sem authorizer. O Billing valida a assinatura `x-signature` (HMAC com o segredo do webhook) e não confia no corpo da notificação: consulta o pagamento em `GET /v1/payments/{id}` antes de responder à saga.
- **Nova tentativa**: pagamento recusado continua em aberto no mesmo link. Link vencido é renovado, depois de conferir no Mercado Pago se não foi pago.
- **Estorno** por `POST /v1/payments/{id}/refunds`, quando dois pagamentos da mesma OS são aprovados.
- Credenciais de teste do Mercado Pago em dev e hom, e usuários de teste para pagar. O access token e o segredo do webhook ficam em secrets do GitHub por ambiente e chegam ao pod como Secret do Kubernetes.

## Consequências

- O cliente escolhe a forma de pagamento (Pix, cartão ou boleto) na página do Mercado Pago, sem que o Billing trate dados de cartão.
- A saga depende de uma notificação externa. Para o caso de notificação perdida, um job no Billing consulta as cobranças em aberto a cada 5 minutos, e a OS espera em AGUARDANDO_PAGAMENTO.
- No ambiente local e nos testes, o Mercado Pago é simulado com WireMock.
