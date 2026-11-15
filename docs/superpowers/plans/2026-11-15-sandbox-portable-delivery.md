# Sandbox-Portable AWS Delivery Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Make Phase 4 state, provisioning, database bootstrap, migrations, and deployments reproducible across temporary AWS Academy accounts without automatic apply or deploy on merge.

**Architecture:** GitHub Variables provide region, state bucket, role ARN, and resource names; GitHub Secrets provide credentials. Terraform uses partial S3 backend configuration, while database bootstrap and schema migrations execute as one-shot Kubernetes Jobs inside the private VPC.

**Tech Stack:** Terraform, AWS CLI, GitHub Actions, S3, EKS, RDS PostgreSQL, Kubernetes, Python 3.12, Alembic, pytest/unittest.

**Spec:** `docs/superpowers/specs/2026-11-15-sandbox-portable-delivery-design.md`

## Global Constraints

- Never commit or print AWS, database, Mercado Pago, or New Relic credentials.
- Pull requests must not require AWS access and must never apply or deploy.
- Applies and deploys run only through `workflow_dispatch` and the `sandbox` GitHub Environment.
- The external S3 state bucket must have versioning, AES256 encryption, and all public access blocked.
- Use state keys `lambda/terraform.tfstate`, `sandbox/terraform.tfstate`, and `database/terraform.tfstate`.
- Keep the RDS private; database bootstrap and migrations run from EKS.
- Preserve Phase 3 tags/releases and do not commit Phase 4 work to `main` or `master` directly.

## Review Focus

- Expired or missing AWS session token: the manual job must stop at identity validation before Terraform.
- Role ARN from another account: the validation script must reject it before plan/apply.
- Missing or inaccessible S3 bucket: backend preflight must fail with the configured bucket name and no apply.
- Password containing URI-reserved characters: Kubernetes `DATABASE_URL` generation must percent-encode credentials or avoid string concatenation.
- Re-running bootstrap/migrations: roles, databases, Secrets, and schemas must converge without duplicate-object failures.

---

### Task 1: Make Lambda Terraform account-portable

**Repository:** `tech-challenge-fiap-lambda`

**Files:**
- Modify: `terraform/versions.tf`
- Modify: `terraform/variables.tf`
- Create: `tests/test_terraform_configuration.py`
- Modify: `README.md`

**Interfaces:**
- Consumes: `TF_VAR_aws_region` and `TF_VAR_lambda_execution_role_arn` from the workflow.
- Produces: partial backend `s3`, account-neutral Lambda configuration, and documented state key `lambda/terraform.tfstate`.

- [ ] **Step 1: Add failing static tests** asserting that `versions.tf` contains `backend "s3" {}`, executable Terraform files do not contain `264040538379`, and `lambda_execution_role_arn` has no account-specific default.
- [ ] **Step 2: Run `poetry run pytest tests/test_terraform_configuration.py -v`** and verify it fails on the hardcoded role/backend absence.
- [ ] **Step 3: Add the partial S3 backend and make `lambda_execution_role_arn` a required validated ARN input; retain `aws_region` as an input supplied by CI.**
- [ ] **Step 4: Run `terraform -chdir=terraform fmt -check -recursive`, `terraform -chdir=terraform init -backend=false`, and `terraform -chdir=terraform validate`; expect success.**
- [ ] **Step 5: Run the complete Lambda test suite and quality checks** with `poetry run pytest --cov=src`, `poetry run black --check .`, and `poetry run isort --check-only .`.
- [ ] **Step 6: Update README** with required Variables, the S3 bootstrap prerequisite, state key, and the current sandbox role example without making it a code default.
- [ ] **Step 7: Commit** with `feat: make lambda terraform backend account portable`.

### Task 2: Replace automatic Lambda apply with validated manual delivery

**Repository:** `tech-challenge-fiap-lambda`

**Files:**
- Modify: `.github/workflows/deploy.yml`
- Create: `scripts/validate-sandbox-config.sh`
- Create: `tests/test_workflow_configuration.py`

**Interfaces:**
- Consumes GitHub Variables: `AWS_REGION`, `TF_STATE_BUCKET`, `EXISTING_IAM_ROLE_ARN`.
- Consumes GitHub Secrets: `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`, `AWS_SESSION_TOKEN`.
- Produces: PR-only CI and manually dispatched plan/apply using `lambda/terraform.tfstate`.

- [ ] **Step 1: Add failing workflow tests** asserting PR CI exists, push-to-main apply does not exist, `workflow_dispatch` exists, environment is `sandbox`, and backend parameters reference GitHub Variables.
- [ ] **Step 2: Add failing shell-contract tests** for missing variables, mismatched STS account/role ARN, inaccessible bucket, and valid configuration using a fake `aws` executable.
- [ ] **Step 3: Implement `scripts/validate-sandbox-config.sh`** to require variables, call `sts get-caller-identity`, compare the role ARN account, verify `iam get-role`, and call `s3api head-bucket` without exposing credentials.
- [ ] **Step 4: Split the workflow** into PR `quality`/Terraform validation and manual `plan_apply`; configure credentials from Secrets, region from Variables, partial backend init, saved plan, and apply in environment `sandbox`.
- [ ] **Step 5: Run `bash -n scripts/validate-sandbox-config.sh`, workflow/static tests, Lambda tests, and `terraform validate`; expect success.**
- [ ] **Step 6: Commit** with `ci: require manual validated lambda deployment`.

### Task 3: Make shared infrastructure backend, role, and region portable

**Repository:** `shared-infra`

**Files:**
- Modify: `terraform/main.tf`
- Modify: `terraform/variables.tf`
- Modify: `environments/sandbox/terraform.tfvars`
- Modify: `.github/workflows/terraform.yml`
- Modify: `scripts/check-fase4-permissions.sh`
- Modify: `tests/test_fase4_static.py`
- Modify: `README.md`

**Interfaces:**
- Consumes Variables: `AWS_REGION`, `TF_STATE_BUCKET`, `EXISTING_IAM_ROLE_ARN`, `LAMBDA_CPF_VALIDATOR_NAME`, `EKS_CLUSTER_NAME`.
- Produces: manually applied shared infrastructure using `sandbox/terraform.tfstate`.

- [ ] **Step 1: Extend static tests** to reject account IDs/backend bucket literals and require the five GitHub Variables plus manual-only apply.
- [ ] **Step 2: Run `python3 -m unittest tests.test_fase4_static -v`** and verify failure against current hardcoded values.
- [ ] **Step 3: Replace the fixed backend with partial S3 configuration; remove role ARN from `terraform.tfvars`; pass region, role, Lambda name, and cluster name through the workflow.**
- [ ] **Step 4: Separate PR validation from `workflow_dispatch` plan/apply** and use the same sandbox preflight contract from Task 2, adapted locally rather than coupled across repositories.
- [ ] **Step 5: Ensure availability zones derive from or are validated against `AWS_REGION`** so changing region cannot leave `us-east-1a/b` silently configured.
- [ ] **Step 6: Run unit/static tests, `terraform fmt -check`, `terraform init -backend=false`, `terraform validate`, and `bash -n` for scripts.**
- [ ] **Step 7: Update README** with Variables/Secrets and manual execution order.
- [ ] **Step 8: Commit** with `feat: make shared infrastructure sandbox portable`.

### Task 4: Make database infrastructure backend and region portable

**Repository:** `database-infra`

**Files:**
- Modify: `terraform/providers.tf`
- Modify: `.github/workflows/terraform.yml`
- Modify: `scripts/plan-database.sh`
- Modify: `scripts/apply-database.sh`
- Modify: `tests/test_terraform_static.py`
- Modify: `README.md`

**Interfaces:**
- Consumes Variables: `AWS_REGION`, `TF_STATE_BUCKET`, `DB_NAME`, `DB_USERNAME`.
- Consumes Secrets: `DB_PASSWORD`, `OS_DB_PASSWORD`, `BILLING_DB_PASSWORD`, and temporary AWS credentials.
- Produces: manually applied private RDS state in `database/terraform.tfstate`.

- [ ] **Step 1: Add failing tests** for partial backend, GitHub Variables, manual-only apply, environment `sandbox`, and absence of the previous account ID.
- [ ] **Step 2: Run `python3 -m unittest tests.test_terraform_static -v`** and verify the new assertions fail.
- [ ] **Step 3: Implement partial backend initialization and pass `TF_VAR_aws_region`, `TF_VAR_db_name`, and `TF_VAR_db_username` from Variables while keeping passwords in Secrets.**
- [ ] **Step 4: Make PR validation local-only and gate remote plan/apply behind `workflow_dispatch` and sandbox preflight.**
- [ ] **Step 5: Run scripts' syntax checks, static tests, `terraform fmt -check`, `terraform init -backend=false`, and `terraform validate`.**
- [ ] **Step 6: Update README** to distinguish master RDS credentials from service credentials.
- [ ] **Step 7: Commit** with `feat: make database infrastructure sandbox portable`.

### Task 5: Bootstrap isolated PostgreSQL databases from EKS

**Repository:** `database-infra`

**Files:**
- Create: `k8s/database-bootstrap-job.yaml`
- Modify: `scripts/bootstrap-logical-databases.sh`
- Create: `scripts/render-database-bootstrap-secret.sh`
- Create: `tests/test_database_bootstrap.py`
- Modify: `README.md`

**Interfaces:**
- Consumes: RDS endpoint output; Variables `DB_NAME`, `DB_USERNAME`, `OS_DATABASE`, `OS_DATABASE_USERNAME`, `BILLING_DATABASE`, `BILLING_DATABASE_USERNAME`; corresponding password Secrets.
- Produces: idempotent roles/databases for OS and Billing inside the private RDS.

- [ ] **Step 1: Add failing tests** for an EKS Job using a non-root security context, Secret references, no literal credentials, and idempotent role/database creation.
- [ ] **Step 2: Add a test with passwords containing `@`, `:`, `/`, and `%`** proving secret values are passed as discrete environment variables rather than interpolated into shell or YAML text.
- [ ] **Step 3: Implement the Kubernetes Job** using a pinned PostgreSQL client image and the existing bootstrap script delivered through a ConfigMap or image-safe mechanism.
- [ ] **Step 4: Implement secret rendering/apply script** using `kubectl create secret ... --dry-run=client -o yaml | kubectl apply -f -`, disabling command echo and never writing rendered YAML to disk.
- [ ] **Step 5: Verify manifest parsing, shell syntax, and bootstrap tests locally.**
- [ ] **Step 6: Document manual dispatch order, completion check, logs, safe rerun, and cleanup.**
- [ ] **Step 7: Commit** with `feat: bootstrap service databases inside eks`.

### Task 6: Make OS Service migrations consume the injected database URL

**Repository:** `tech-challenge-fiap-os-service`

**Files:**
- Modify: `migrations/env.py`
- Modify: `.github/workflows/pipeline.yml`
- Modify: `k8s/migration-job.yaml`
- Create: `tests/unit/infrastructure/database/test_alembic_environment.py`
- Create: `scripts/sync-k8s-secrets.sh`
- Modify: `README.md`

**Interfaces:**
- Consumes: GitHub service password/New Relic/AWS Secrets, RDS endpoint, and OS database Variables.
- Produces: `os-service-secrets`, an Alembic migration Job using the deployed image digest, and manual deployment after migration success.

- [ ] **Step 1: Add a failing test** asserting `DATABASE_URL` overrides the development URL in Alembic configuration and missing `DATABASE_URL` cannot be used in sandbox migration mode.
- [ ] **Step 2: Modify `migrations/env.py`** to call `config.set_main_option("sqlalchemy.url", database_url)` before engine creation.
- [ ] **Step 3: Add workflow tests** requiring PR build-only behavior and manual secret-sync/migrate/deploy behavior.
- [ ] **Step 4: Implement safe Secret synchronization** and create `DATABASE_URL` with percent-encoded username/password components.
- [ ] **Step 5: Update the migration workflow** to apply/update the Job with the immutable image, wait for success, and only then roll out the Deployment.
- [ ] **Step 6: Run the full OS quality gate and Kubernetes manifest validation.**
- [ ] **Step 7: Commit** with `feat: run os migrations with injected database credentials`.

### Task 7: Make Billing Service migrations and payment secrets deploy safely

**Repository:** `tech-challenge-fiap-billing-service`

**Files:**
- Modify: `migrations/env.py`
- Modify: `.github/workflows/pipeline.yml`
- Modify: `k8s/migration-job.yaml`
- Create: `tests/unit/infrastructure/database/test_alembic_environment.py`
- Create: `scripts/sync-k8s-secrets.sh`
- Modify: `README.md`

**Interfaces:**
- Consumes: Billing database, New Relic, temporary AWS, `MERCADO_PAGO_ACCESS_TOKEN`, and `MERCADO_PAGO_WEBHOOK_SECRET` Secrets.
- Produces: `billing-service-secrets`, migrated Billing schema, and manual rollout.

- [ ] **Step 1: Add failing Alembic and workflow tests** equivalent to Task 6 plus assertions that both Mercado Pago secrets are required for sandbox deployment and never echoed.
- [ ] **Step 2: Make Alembic consume `DATABASE_URL`** before creating its engine.
- [ ] **Step 3: Implement safe Kubernetes Secret synchronization** with percent-encoded database URL components and direct Mercado Pago secret literals.
- [ ] **Step 4: Make the manual workflow publish the immutable image, synchronize Secrets, run/wait for migrations, then roll out Billing.**
- [ ] **Step 5: Run all Billing unit/contract tests, coverage/quality gates, shell checks, and manifest validation.**
- [ ] **Step 6: Commit** with `feat: deploy billing with database and payment secrets`.

### Task 8: Make Execution Service deployment manual and refreshable

**Repository:** `tech-challenge-fiap-execution-service`

**Files:**
- Modify: `.github/workflows/pipeline.yml`
- Create: `scripts/sync-k8s-secrets.sh`
- Create: `tests/test_workflow_configuration.py`
- Modify: `README.md`

**Interfaces:**
- Consumes temporary AWS and New Relic Secrets; Variables `AWS_REGION`, `EKS_CLUSTER_NAME`, `K8S_DEPLOYMENT`, `DYNAMODB_TABLE`.
- Produces: refreshed Kubernetes credentials and manually deployed Execution Service.

- [ ] **Step 1: Add failing tests** for PR build-only behavior, manual deploy, required DynamoDB table variable, and no automatic push deployment.
- [ ] **Step 2: Implement safe Secret synchronization** for temporary AWS and New Relic credentials.
- [ ] **Step 3: Change the workflow** to publish and deploy only by manual dispatch after validating DynamoDB/SQS resources.
- [ ] **Step 4: Run the full Execution quality gate, shell checks, and manifest validation.**
- [ ] **Step 5: Commit** with `ci: make execution deployment sandbox controlled`.

### Task 9: Bootstrap and simulate the GitHub runners against AWS

**Repositories:** `tech-challenge-fiap-lambda`, `shared-infra`, `database-infra`

**Files:**
- No committed credential files.
- Update only documentation/evidence files after successful execution.

**Interfaces:**
- Consumes local `~/.aws/credentials` after unsetting credential environment variables.
- Produces the S3 backend and evidence for read-only preflight/plan; apply remains separately authorized through manual workflows.

- [ ] **Step 1: Unset `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`, `AWS_SESSION_TOKEN`, and `AWS_SECURITY_TOKEN` in the command session; verify STS account equals `891377055171`.**
- [ ] **Step 2: Create `terraform-state-891377055171-us-east-1`** with the user-approved `aws s3api create-bucket` command for `us-east-1`.
- [ ] **Step 3: Enable versioning, AES256 encryption, and full public-access blocking.**
- [ ] **Step 4: Verify bucket location, versioning, encryption, public-access block, and object operations required by `use_lockfile`; do not upload secrets.**
- [ ] **Step 5: Simulate each runner's preflight and `terraform init` with its state key, then run `terraform plan` only.**
- [ ] **Step 6: Review plans for Lambda, shared infrastructure, and database infrastructure before any manual apply.**
- [ ] **Step 7: Record sanitized command results and known permission limits in Phase 4 documentation.**

### Task 10: Synchronize delivery documentation and evidence

**Repository:** `architecture-docs`

**Files:**
- Modify: `fase-4/deployment.md`
- Modify: `fase-4/infrastructure.md`
- Modify: `fase-4/known-limitations.md`
- Modify: `fase-4/delivery-checklist.md`
- Modify: `fase-4/aws-sandbox-validation.md`

**Interfaces:**
- Consumes: final workflow names, Variables/Secrets matrix, state keys, and sanitized validation results from Tasks 1–9.
- Produces: one authoritative operator sequence and delivery evidence checklist.

- [ ] **Step 1: Update the deployment sequence** from S3 bootstrap through Lambda, shared infra, RDS, database bootstrap, migrations, and services.
- [ ] **Step 2: Add a repository-by-repository Variables/Secrets table** without values for secrets.
- [ ] **Step 3: Document credential expiry and the manual refresh/restart procedure.**
- [ ] **Step 4: Document Mercado Pago test credential acquisition and webhook secret configuration using official links.**
- [ ] **Step 5: Run contract/BDD documentation tests and Markdown/link checks available in the repository.**
- [ ] **Step 6: Commit** with `docs: add portable sandbox delivery runbook`.

## Final Verification

- [ ] Run every repository's full test and coverage gate independently.
- [ ] Run `terraform fmt -check`, `init -backend=false`, and `validate` in all three Terraform repositories.
- [ ] Parse every GitHub Actions YAML and Kubernetes manifest.
- [ ] Confirm no executable file contains `264040538379` or a credential value.
- [ ] Confirm PR workflows perform no AWS mutation and merges trigger no apply/deploy.
- [ ] Run read-only AWS preflight with fresh credentials, then obtain explicit approval before creating the S3 bucket or applying any Terraform.
- [ ] Confirm all work remains on feature branches and review diffs before commits/pushes.
