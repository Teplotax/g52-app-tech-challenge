# ADR-007: Divisão em três microsserviços

- **Status:** Aceita
- **Data:** 2026-12

## Contexto

A oficina passou a operar em escala nacional, com várias filiais. O monolito da Fase 3 concentrava atendimento, diagnóstico, estoque, orçamento e entrega em um só deploy e um só banco. O enunciado da Fase 4 pede no mínimo três microsserviços, cada um com repositório, infraestrutura e banco próprios, e sugere a divisão em OS, Orçamento e Pagamento, e Execução e Produção.

## Decisão

Três serviços, com fronteiras nos dados que cada área da oficina escreve:

| Serviço | Dono de |
|---|---|
| OS Service | Cliente, veículo, marca e modelo, ordem de serviço, histórico de status e saga |
| Billing Service | Orçamento, aprovação, pagamento, estorno e nota fiscal |
| Execution Service | Catálogo, estoque, reservas, diagnóstico e fila de execução |

O catálogo de peças, insumos e serviços fica no Execution, e não em um quarto serviço, porque a reserva de estoque precisa ser atômica com o saldo do item. Separar catálogo e estoque obrigaria uma saga só para reservar peças.

Cliente e veículo ficam no OS Service, e não em um serviço de cadastro, porque toda OS nasce deles e eles mudam pouco.

O detalhamento está em [microsservicos.md](../microsservicos.md).

## Consequências

- Cada serviço tem pipeline, deploy, escala e banco independentes.
- Preço e itens passam a viajar nas mensagens. O Billing não pergunta preço ao Execution; recebe os itens precificados no diagnóstico.
- A tela "detalhe da OS" do OS Service passa a mostrar um resumo do orçamento, guardado como cópia a partir das respostas do Billing.
- O monolito vira a origem do código e é desativado depois da migração (H11).
