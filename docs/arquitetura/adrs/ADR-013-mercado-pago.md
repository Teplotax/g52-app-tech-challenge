# ADR-013: Pagamento com Mercado Pago Checkout Pro

- **Status:** Aceita
- **Data:** 2026-12

## Contexto

O Billing Service precisa registrar e verificar pagamentos integrando com o Mercado Pago. O cliente paga depois de aprovar o orçamento, de forma assíncrona, e a saga precisa saber o resultado.

## Decisão

- **Checkout Pro**: ao receber `CriarCobranca`, o Billing cria uma preferência com `external_reference` igual ao ID da OS, `notification_url` apontando para o webhook e uma data de expiração igual ao prazo de pagamento. O link vai para o cliente por e-mail e na resposta `CobrancaCriada`.
- **Webhook** `POST /webhooks/mercadopago`, exposto no Gateway sem authorizer. O Billing valida a assinatura `x-signature` (HMAC com o segredo do webhook) e não confia no corpo da notificação: consulta o pagamento em `GET /v1/payments/{id}` antes de responder à saga.
- **Estorno** por `POST /v1/payments/{id}/refunds`, na compensação `EstornarPagamento`.
- Credenciais de teste do Mercado Pago em dev e hom, e usuários de teste para pagar. O access token e o segredo do webhook ficam em secrets do GitHub por ambiente e chegam ao pod como Secret do Kubernetes.

## Consequências

- O cliente escolhe a forma de pagamento (Pix, cartão ou boleto) na página do Mercado Pago, sem que o Billing trate dados de cartão.
- A saga depende de uma notificação externa. Se ela não chegar, o prazo de pagamento vence e a compensação corre. Um job no Billing também consulta, a cada 5 minutos, as cobranças pendentes, para o caso de notificação perdida.
- No ambiente local e nos testes, o Mercado Pago é simulado com WireMock.
