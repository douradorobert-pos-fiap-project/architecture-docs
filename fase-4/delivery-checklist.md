# Checklist de entrega

## Código e qualidade

- [x] Três serviços independentes, Dockerfiles, manifests e pipelines.
- [x] Cobertura local: OS 97,23% (59 testes), Billing 94,97% (68), Execution 93,65% (52); quality gates aprovados.
- [x] Saga, mensageria, Inbox/Outbox, compensações e BDD versionados.
- [x] Swagger/OpenAPI nativo em cada FastAPI (`/docs`, `/openapi.json`).
- [x] Bucket de state criado e validado com versionamento, AES-256, bloqueio público e operações de lockfile.
- [x] Backend remoto inicializado e Terraform validado nos três repositórios.
- [x] Lambda plan: 1 criação, 0 alterações, 0 destruições.
- [x] Shared plan revisado: 65 criações, incluindo SQS/DLQ e DynamoDB; bloqueado somente pela Lambda ausente.
- [x] Database plan bloqueado de forma esperada pela VPC ainda ausente.
- [ ] Fazer push das branches e atualizar/criar PRs.
- [ ] Configurar Variables, Secrets, environment `sandbox` e proteção de `main`.
- [ ] Executar manualmente e revisar os applies na ordem documentada.
- [ ] Executar pipelines remotos e anexar artifacts/prints.
- [ ] Configurar credenciais e webhook de teste do Mercado Pago.
- [ ] Executar smoke/BDD no ambiente implantado e coletar evidências de New Relic.

## PDF

- [ ] Nomes e RM dos participantes.
- [ ] Links dos três serviços, infraestrutura e documentação.
- [ ] Link público/não listado do vídeo.
- [ ] Diagrama geral, limites, Saga, persistência, mensageria e decisões.
- [ ] Evidências de cobertura, CI/CD, Kubernetes e observabilidade.

## Roteiro do vídeo — máximo 15 minutos

1. Contexto, três bounded contexts e diagrama (2 min).
2. Bancos isolados, SQS/ElasticMQ e contratos (2 min).
3. Fluxo feliz completo e Swagger (4 min).
4. Falha, idempotência e compensação da Saga (2 min).
5. Testes, cobertura e quality gates (2 min).
6. Pipeline e deploy de um serviço após gates (2 min).
7. New Relic por `order_id`, `saga_id` e `correlation_id`; limitações (1 min).

Não demonstrar cobrança real nem exibir credenciais/dados pessoais.
