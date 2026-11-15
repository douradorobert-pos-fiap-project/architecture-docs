# Limitações conhecidas

- As credenciais AWS Academy são temporárias e precisam ser renovadas no GitHub e nos Secrets Kubernetes. Os recursos podem desaparecer após reset do Sandbox.
- Consultas foram confirmadas para SQS, DynamoDB, ECR, EKS, RDS, Lambda e IAM, mas `list`/`describe` não garantem permissão para criar todos os recursos.
- O plan de `shared-infra` depende da existência prévia de `CpfValidatorTest`; ele bloqueia enquanto a Lambda não for aplicada.
- O plan de `database-infra` depende de `sandbox-vpc`; ele bloqueia até `shared-infra` ser aplicado.
- Não houve `terraform apply`, deploy AWS, push das alterações locais ou merge nesta etapa.
- O bootstrap dos bancos lógicos precisa executar dentro do EKS para alcançar o RDS privado.
- A URL de webhook do Mercado Pago só poderá ser registrada após o endpoint público existir. A integração foi validada com fakes e contract tests; nenhuma cobrança real foi feita.
- A assinatura secreta pode variar conforme o produto Mercado Pago. Para QR Code sem validação por assinatura, confirme a estratégia com a documentação/suporte antes da demonstração.
- Links remotos finais, participantes, vídeo e evidências visuais dependem da equipe.
