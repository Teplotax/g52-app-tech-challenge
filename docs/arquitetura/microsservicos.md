# Microsserviços

A divisão segue as áreas da oficina citadas no enunciado: atendimento (OS), cobrança (Billing) e produção (Execution). Cada serviço é dono de um conjunto de dados que só ele escreve e lê. Os outros serviços recebem nas mensagens o que precisam, como cópia.

## Critérios da divisão

- **Uma razão para mudar por serviço.** Preço, pagamento e nota fiscal mudam por motivos comerciais. Estoque e fila mudam com a operação da oficina. O ciclo de vida da OS muda com o atendimento.
- **Consistência forte só dentro do serviço.** A reserva de estoque precisa ser atômica entre várias peças, e isso fica inteiro no Execution. A cobrança e o estorno ficam inteiros no Billing. Entre serviços, a consistência é eventual, coordenada pela saga.
- **Dados com formatos diferentes.** O catálogo é lido por tipo de peça e por modelo, com documentos de formato variado, e combina com DynamoDB. Orçamento e pagamento exigem transação e relatórios, e combinam com PostgreSQL.
- **Sem chamada síncrona entre serviços.** Nenhum serviço depende de outro estar no ar para responder ao usuário. Se um cair, as mensagens esperam na fila.

## OS Service

| Item | Detalhe |
|---|---|
| Repositório | `g52-os-service-tech-challenge` |
| Banco | RDS PostgreSQL (o da Fase 3), migrations Flyway |
| Dados | Clientes, endereços, veículos, marcas, modelos, ordens de serviço, histórico de status, resumo do orçamento (cópia), instâncias da saga, outbox |
| Filas | Consome `os-saga-replies`. Publica em `billing-commands`, `execution-commands` e `auth-clientes` |
| Papel na saga | Orquestrador: decide o próximo passo, dispara compensações e controla timeouts |

Rotas:

| Rota | Quem usa |
|---|---|
| `/clientes`, `/clientes/{id}`, `/clientes/documento/{documento}` e `/clientes/documento/{documento}/veiculos` | Equipe (cliente consulta só o próprio cadastro) |
| `/veiculos`, `/marcas`, `/marcas/{id}/modelos` | Equipe |
| `POST /ordensDeServico` | Equipe, inicia a saga |
| `GET /ordensDeServico`, `GET /ordensDeServico/{id}` | Equipe e cliente (só as próprias OS) |
| `POST /ordensDeServico/{id}/cancelar` | Equipe, dispara a compensação |
| `POST /ordensDeServico/{id}/entregar` | Equipe |
| `GET /ordensDeServico/{id}/saga` | Equipe, mostra os passos e as compensações executadas |

Origem no monolito: `ClienteController`, `VeiculoController`, `MarcaController`, `CreateOrdemController`, `FindOrdemController`, `ListOrdemController`, `CancelOrdemController`, `EntregarOrdemController` e `UpdateOrdemStatusUseCase` (a tabela de transições de status).

## Billing Service

| Item | Detalhe |
|---|---|
| Repositório | `g52-billing-service-tech-challenge` |
| Banco | RDS PostgreSQL próprio, criado pelo Terraform do repositório, migrations Flyway |
| Dados | Orçamentos, itens precificados, aprovações (total ou parcial), pagamentos, notificações recebidas do Mercado Pago, estornos, outbox |
| Filas | Consome `billing-commands`. Publica em `os-saga-replies` |
| Integrações | Mercado Pago (Checkout Pro, consulta de pagamento e estorno) e SMTP |
| Papel na saga | Gera o orçamento, recebe a aprovação, cobra, estorna e emite a nota fiscal |

Rotas:

| Rota | Quem usa |
|---|---|
| `GET /orcamentos/{osId}` | Equipe e cliente (só o próprio) |
| `POST /ordensDeServico/{id}/aprovar` | Cliente (token por CPF) ou equipe; mantém o caminho da Fase 3 |
| `POST /ordensDeServico/{id}/recusar` | Cliente ou equipe |
| `GET` e `POST /aprovacao/{id}?token=...` | Página do link enviado por e-mail, sem login |
| `GET /pagamentos/{osId}` | Equipe e cliente (só o próprio) |
| `POST /webhooks/mercadopago` | Mercado Pago, validado pela assinatura `x-signature` |

Origem no monolito: `CalculateOrdemPriceUseCase` (parte de preço), `RequestApprovalController`, `ApproveOrdemController`, `ApprovalLinkController`, os gateways de PDF e e-mail do orçamento e da nota fiscal. A integração com o Mercado Pago é nova.

## Execution Service

| Item | Detalhe |
|---|---|
| Repositório | `g52-execution-service-tech-challenge` |
| Banco | DynamoDB on-demand, tabelas criadas pelo Terraform do repositório |
| Dados | Catálogo de serviços, peças e insumos com aplicação por modelo e ano, estoque e reservas, diagnósticos, fila de execução, outbox |
| Filas | Consome `execution-commands`. Publica em `os-saga-replies` |
| Papel na saga | Diagnostica, reserva e libera estoque, controla a aquisição, executa e finaliza |

Rotas:

| Rota | Quem usa |
|---|---|
| `/servicos`, `/pecas`, `/insumos`, `/estoque` | Equipe, administração do catálogo e do estoque |
| `POST /execucoes/{osId}/diagnostico` | Mecânico, registra os serviços necessários |
| `GET /execucoes`, `GET /execucoes/{osId}` | Equipe, fila de execução |
| `POST /execucoes/{osId}/iniciar` e `/finalizar` | Mecânico |
| `GET` e `POST /aquisicao/{osId}?token=...` | Link enviado ao setor de compras, sem login |

Origem no monolito: `ServicoController`, `PecaController`, `InsumoController`, `EstoqueController`, `AddServicosController`, `EvaluateOrdemController`, `ExecuteOrdemController`, `FinalizeOrdemController`, `AquisicaoLinkController`, a parte de reserva do `CalculateOrdemPriceUseCase` e o e-mail de aquisição.

### Tabelas DynamoDB

| Tabela | Chave | Índices | Uso |
|---|---|---|---|
| `catalogo` | `pk` = `SERVICO#{id}`, `PECA#{sku}`, `INSUMO#{sku}` ou `EAN#{ean}`; `sk` = `DADOS` ou `APLICACAO#{modeloId}#{anoInicio}` | GSI por tipo de peça ou insumo; GSI por modelo | Catálogo e preço; estoque, reservado e disponível no item `DADOS` |
| `execucoes` | `pk` = `OS#{osId}`; `sk` = `DADOS` ou `RESERVA#{tipo}#{sku}` | GSI por status, para a fila | Andamento, diagnóstico e itens no `DADOS`; uma linha por item reservado |
| `mensagens` | `pk` = `MSG#{messageId}` | GSI das pendentes de envio; TTL de 7 dias | Deduplicação no consumo e outbox |

A reserva de várias peças é uma única `TransactWriteItems`, com condição `disponivel >= quantidade` em cada item (`disponivel` é gravado junto com `estoque` e `reservado`, porque a condição do DynamoDB não faz conta). Ou reserva tudo, ou nada.

## Dados compartilhados por cópia

| Dado | Dono | Quem recebe a cópia | Como chega |
|---|---|---|---|
| Nome, e-mail e documento do cliente | OS | Billing | No comando `GerarOrcamento` |
| Modelo e ano do veículo | OS | Execution | No comando `IniciarDiagnostico` |
| Itens do diagnóstico com preço de catálogo | Execution | Billing | Na resposta `DiagnosticoConcluido`, repassada pelo orquestrador |
| Resumo do orçamento e valor aprovado | Billing | OS | Nas respostas `OrcamentoGerado` e `OrcamentoAprovado` |
| CPF e situação do cliente | OS | Lambda de autenticação | Evento `ClienteAtualizado` na fila `auth-clientes` |

## Marcas e modelos

Marcas e modelos ficam no OS Service, porque descrevem o veículo do cliente. O catálogo do Execution guarda o ID e o nome do modelo na aplicação de cada peça, sem consultar o OS Service. Quando a equipe cadastra uma aplicação nova, informa o ID e o nome do modelo, que já aparecem na listagem de modelos do OS Service.
