# ADR-009: Cluster EKS compartilhado e ALB único

- **Status:** Aceita
- **Data:** 2026-12

## Contexto

Cada microsserviço precisa de infraestrutura e deploy próprios em Kubernetes. Na Fase 3, a aplicação era exposta por um NLB próprio, criado por um `Service` do tipo `LoadBalancer`, e o MailPit por outro. Repetir isso daria um NLB por serviço. Um cluster EKS por serviço custaria US$ 73 por mês só de plano de controle, por cluster e por ambiente.

## Decisão

- Os três serviços rodam no cluster `eks-tech-challenge-{env}` que já existe, cada um no seu namespace (`os`, `billing`, `execution`), com service account, role IRSA, ConfigMap, Secret, HPA e Ingress próprios.
- Cada serviço declara o seu `Ingress` no próprio repositório. O AWS Load Balancer Controller, que já está no cluster, agrupa os três num único ALB pela anotação `alb.ingress.kubernetes.io/group.name: g52-{env}`.
- O API Gateway encaminha cada rota para o ALB, e o ALB separa por caminho. O contrato passa a usar a stage variable `albHost` no lugar de `appHost`.
- Cada serviço cria no próprio repositório o que é dele: namespace e manifestos no deploy, e pelo Terraform a role IRSA, o repositório ECR, a fila de entrada e o banco. O `g52-infra-eks-tech-challenge` só mantém o cluster, o AWS Load Balancer Controller e o node group, que passa a ir até 4 nós `t3.small` para comportar os três serviços.

## Consequências

- Um ALB por ambiente, em vez de um NLB por serviço.
- Os serviços ficam isolados por namespace, quota e role. Um serviço não lê o Secret do outro.
- O deploy de um serviço não toca nos outros: cada pipeline só aplica os manifestos do seu namespace.
- O ALB é público, como era o NLB. A proteção continua sendo o JWT validado também em cada serviço ([RFC-003](../rfcs/RFC-003-estrategia-de-autenticacao.md)).
- Se a regra do grupo de Ingress de um serviço tiver erro, ela pode afetar o ALB compartilhado. Por isso cada serviço usa uma prioridade (`group.order`) própria e caminhos que não se sobrepõem.
