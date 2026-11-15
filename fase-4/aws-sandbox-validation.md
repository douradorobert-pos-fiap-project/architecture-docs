# Validação do AWS Academy Sandbox

## Sessão validada

Validação realizada em 2026-11-15, região `us-east-1`:

- conta: `891377055171`;
- principal: sessão assumida `voclabs`;
- role existente: `arn:aws:iam::891377055171:role/LabRole`;
- consultas de SQS, DynamoDB, ECR, EKS, RDS, Lambda e IAM: permitidas;
- Lambda `CpfValidatorTest`: ausente;
- VPC/EKS/RDS da solução: ausentes antes dos applies.

Credenciais antigas exportadas foram removidas da sessão. A AWS CLI leu `~/.aws/credentials`; nenhum valor foi impresso ou persistido nesta documentação.

## Backend S3

Foi criado `terraform-state-891377055171-us-east-1`. As verificações confirmaram:

- região `us-east-1` (`LocationConstraint=null` é a representação da API);
- versionamento `Enabled`;
- criptografia padrão `AES256`;
- os quatro controles de bloqueio público habilitados;
- PutObject, GetObject e DeleteObject permitidos com conteúdo temporário não sensível;
- objeto de validação removido por delete marker.

## Simulação dos runners

### Lambda

Preflight, backend `lambda/terraform.tfstate`, `terraform validate` e `terraform plan` passaram. Resultado: **1 a criar, 0 a alterar, 0 a destruir**, referente a `CpfValidatorTest` usando `LabRole`. Nenhum plan foi aplicado.

### Shared infrastructure

Backend `sandbox/terraform.tfstate` e `terraform validate` passaram. Conta, role e bucket foram validados. O preflight e o fim do plan bloquearam na leitura de `CpfValidatorTest`, corretamente ausente.

Antes desse erro de dependência, o plan calculou **65 criações, 0 alterações e 0 destruições**. Os outputs incluem três filas, três DLQs e `sandbox-execution-service`. A validação detectou toggles ausentes do tfvars; isso foi corrigido com teste de regressão e commit próprio.

### Database infrastructure

Backend `database/terraform.tfstate` e `terraform validate` passaram. O preflight e o plan bloquearam porque `sandbox-vpc` ainda não existe, dependência esperada de `shared-infra`. Nenhum banco foi criado.

## Conclusão e limites

O Sandbox suporta o backend S3 e as consultas necessárias para planejar a solução. A capacidade efetiva de criação dos recursos compartilhados só será comprovada no apply manual. A ordem obrigatória é Lambda → shared-infra → database-infra → bootstrap/migrations → serviços.

SQS e DynamoDB permanecem habilitados no tfvars porque são requisitos funcionais. Desenvolvimento, testes integrados, BDD e CI continuam usando ElasticMQ e DynamoDB Local. Caso uma criação seja negada, registre o erro e avalie um fallback explícito; não desabilite silenciosamente recursos obrigatórios.
