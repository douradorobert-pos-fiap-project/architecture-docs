# Infraestrutura

`shared-infra` preserva VPC, EKS, NLB, API Gateway e observabilidade da Fase 3 e acrescenta três ECRs imutáveis, rotas por contexto, três filas SQS com DLQs e a tabela DynamoDB do Execution Service. O sandbox habilita explicitamente `enable_messaging=true` e `enable_execution_dynamodb=true`; os defaults continuam seguros (`false`) para outras contas.

`database-infra` mantém um único RDS PostgreSQL privado e oferece bootstrap idempotente de dois bancos lógicos e usuários isolados. OS e Billing possuem migrations independentes; nenhum serviço acessa o banco do outro. Execution usa DynamoDB.

O backend remoto é parcial e recebe bucket/região no runtime. As chaves são independentes:

- Lambda: `lambda/terraform.tfstate`;
- compartilhada: `sandbox/terraform.tfstate`;
- banco: `database/terraform.tfstate`.

O bucket `terraform-state-891377055171-us-east-1` foi criado em 2026-11-15 com versionamento, criptografia AES-256 e bloqueio público integral. Put/Get/Delete foram comprovados com conteúdo não sensível, atendendo ao `use_lockfile` do Terraform.

Cada serviço possui Dockerfile, Deployment, Service, HPA, ConfigMap e Secret de exemplo; OS e Billing também possuem Job de migration. Secrets reais são renderizados diretamente no Kubernetes pelos workflows, sem arquivos intermediários versionados.

Nenhum `terraform apply` ou deploy de aplicação foi realizado durante esta validação. O estado atual está em [aws-sandbox-validation.md](aws-sandbox-validation.md).
