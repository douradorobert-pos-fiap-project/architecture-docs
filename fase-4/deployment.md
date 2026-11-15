# Implantação

Nenhum merge em `main` executa deploy. Pull requests rodam qualidade e build local; publicação, `terraform apply`, migrations e rollout exigem `workflow_dispatch` no environment protegido `sandbox`.

## Sequência operacional

1. Renove as credenciais do AWS Academy e atualize `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY` e `AWS_SESSION_TOKEN` nos repositórios. Configure `AWS_REGION=us-east-1`, `TF_STATE_BUCKET=terraform-state-891377055171-us-east-1` e `EXISTING_IAM_ROLE_ARN=arn:aws:iam::891377055171:role/LabRole` onde aplicável.
2. Confirme o bucket de state com versionamento, AES-256 e bloqueio público. Ele já foi criado na conta `891377055171`; após um reset do Academy, repita o bootstrap se o recurso tiver sido removido.
3. Execute manualmente `tech-challenge-fiap-lambda`. Revise o plan de uma criação e só então autorize o apply de `CpfValidatorTest`.
4. Execute manualmente `shared-infra`. O preflight exige a Lambda. Revise o plan antes do apply; ele cria VPC/EKS/ECR/API Gateway, SQS/DLQs e DynamoDB.
5. Execute manualmente `database-infra`. O preflight exige `sandbox-vpc`; revise e aplique o RDS privado.
6. Obtenha os outputs do RDS e configure endpoint, porta, nomes/usuários e senhas. Atualize o kubeconfig e execute o Job `k8s/database-bootstrap-job.yaml` para criar os bancos e usuários de OS e Billing dentro do EKS.
7. Execute manualmente OS Service. O workflow sincroniza Secret, executa `alembic upgrade head`, espera o Job e só depois faz rollout por digest.
8. Execute manualmente Billing Service, com o mesmo gate de migration e as credenciais de teste do Mercado Pago.
9. Execute manualmente Execution Service. O workflow valida DynamoDB e SQS, atualiza as credenciais temporárias e faz rollout por digest.
10. Valide `/health`, rollouts, logs correlacionados e o fluxo BDD completo, sem cobrança real.

## GitHub Variables e Secrets

| Repositório | Variables | Secrets |
|---|---|---|
| `tech-challenge-fiap-lambda` | `AWS_REGION`, `TF_STATE_BUCKET`, `EXISTING_IAM_ROLE_ARN` | `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`, `AWS_SESSION_TOKEN` |
| `shared-infra` | `AWS_REGION`, `TF_STATE_BUCKET`, `EXISTING_IAM_ROLE_ARN`, `LAMBDA_CPF_VALIDATOR_NAME`, `EKS_CLUSTER_NAME` | credenciais AWS, `NEW_RELIC_LICENSE_KEY` |
| `database-infra` | `AWS_REGION`, `TF_STATE_BUCKET`, `DB_NAME`, `DB_USERNAME` | credenciais AWS, `DB_PASSWORD` |
| OS Service | `AWS_REGION`, `EKS_CLUSTER_NAME`, `RDS_ENDPOINT`, `DB_PORT`, `OS_DATABASE`, `OS_DATABASE_USERNAME` | credenciais AWS, `OS_DB_PASSWORD`, `NEW_RELIC_LICENSE_KEY` |
| Billing Service | `AWS_REGION`, `EKS_CLUSTER_NAME`, `RDS_ENDPOINT`, `DB_PORT`, `BILLING_DATABASE`, `BILLING_DATABASE_USERNAME` | credenciais AWS, `BILLING_DB_PASSWORD`, `NEW_RELIC_LICENSE_KEY`, `MERCADO_PAGO_ACCESS_TOKEN`, `MERCADO_PAGO_WEBHOOK_SECRET` |
| Execution Service | `AWS_REGION`, `EKS_CLUSTER_NAME`, `K8S_DEPLOYMENT`, `DYNAMODB_TABLE` | credenciais AWS, `NEW_RELIC_LICENSE_KEY` |

Não copie secrets para `.tfvars`, manifests, logs ou documentação. Para Execution, use `K8S_DEPLOYMENT=execution-service` e `DYNAMODB_TABLE=sandbox-execution-service`.

## Renovação da sessão Academy

Quando a sessão expirar, atualize os três secrets AWS em todos os repositórios antes de qualquer execução manual. Reinicie os workflows necessários; os scripts de sincronização renovam as credenciais nos Secrets Kubernetes. Pods com credenciais antigas precisam de novo rollout. Nunca reutilize um plan produzido com outra sessão ou conta.

## Mercado Pago em ambiente de teste

1. No [Painel de integrações](https://www.mercadopago.com.br/developers/panel/app), crie ou selecione a aplicação.
2. Selecione **Teste** e copie somente o Access Token de teste conforme a [documentação oficial de credenciais](https://www.mercadopago.com.br/developers/pt/docs/checkout-api-orders/resources/credentials). Cadastre-o como `MERCADO_PAGO_ACCESS_TOKEN` no environment `sandbox` do Billing Service.
3. Em Webhooks, configure a URL pública de teste, selecione os eventos necessários e salve. Copie a assinatura secreta conforme a [documentação oficial de Webhooks](https://www.mercadopago.com.br/developers/pt/docs/your-integrations/notifications/webhooks) para `MERCADO_PAGO_WEBHOOK_SECRET`.
4. Não use credenciais de produção nem efetue cobranças reais. Se a URL ainda não existir, configure o webhook depois do API Gateway/serviço estar disponível.
