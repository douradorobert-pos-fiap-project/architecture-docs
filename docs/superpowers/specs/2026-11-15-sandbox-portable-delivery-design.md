# Portable Sandbox Delivery Design

## Intent

Make the Phase 4 AWS delivery portable across temporary AWS Academy accounts. Account-specific values must be supplied by GitHub Variables, credentials by GitHub Secrets, and every Terraform apply or application deploy must be explicitly dispatched rather than triggered by a merge.

## Goals

- Persist Lambda, shared-infrastructure, and database Terraform state in one pre-created encrypted/versioned S3 bucket with a distinct key per repository.
- Remove the previous AWS account ID, region, state bucket, and LabRole ARN from executable configuration.
- Validate that the active AWS credentials, configured role, region, and state bucket refer to the same sandbox before planning or applying.
- Keep temporary AWS, database, New Relic, and Mercado Pago credentials in GitHub Secrets for the sandbox demonstration.
- Create isolated OS and Billing PostgreSQL databases from inside EKS, then run each service's Alembic migrations from an EKS Job.

## Non-goals

- Creating the state bucket with the Terraform configuration that consumes it.
- Introducing OIDC, new IAM roles, AWS Secrets Manager, production credentials, or a public RDS endpoint.
- Persisting AWS Academy credentials beyond the lifetime of the current sandbox session.

## Constraints

- The S3 bucket is an external bootstrap prerequisite.
- GitHub-hosted runners cannot reach the private RDS endpoint.
- AWS Academy credentials expire and must be replaced in GitHub Secrets.
- No apply or deploy runs on pull requests or automatically on pushes to `main`.
- No credential or generated Kubernetes Secret manifest may be committed or uploaded as an artifact.

## Approaches

1. Hardcode the current account and region. Rejected because every sandbox rotation would require code changes.
2. Supply backend settings and AWS-specific values through GitHub Variables. Selected because it keeps state keys stable while allowing account, bucket, role, and region to change without commits.
3. Infer every value from STS. Rejected because STS can identify the account but cannot safely determine which bucket or IAM role the project intends to use.

## Design

Each Terraform repository declares an empty S3 backend. Its workflow invokes `terraform init` with `TF_STATE_BUCKET`, `AWS_REGION`, and a repository-specific state key. `EXISTING_IAM_ROLE_ARN` is passed as a Terraform variable; STS is used to verify that its account component matches the active credentials. Pull requests run local tests, formatting, `terraform init -backend=false`, and validation. A manually dispatched job initializes the remote backend, plans, and applies through the protected `sandbox` GitHub Environment.

The bootstrap bucket is created manually with versioning, AES-256 server-side encryption, and complete public-access blocking. State keys are `lambda/terraform.tfstate`, `sandbox/terraform.tfstate`, and `database/terraform.tfstate`.

GitHub Secrets hold temporary AWS keys, master and service database passwords, New Relic license, and Mercado Pago test credentials. Workflows materialize Kubernetes Secrets with `kubectl create secret --dry-run=client -o yaml | kubectl apply -f -` without logging or retaining the rendered YAML.

Terraform creates the private RDS instance only. A one-shot EKS bootstrap Job connects with the master database credential and idempotently creates `os_service_db`/`os_service_user` and `billing_service_db`/`billing_service_user`. OS and Billing migration Jobs then run `alembic upgrade head` with their own `DATABASE_URL`. Their Alembic environments must explicitly replace the checked-in development URL with `DATABASE_URL`.

## Verified Starting State — 2026-11-15

- Active account: `891377055171`.
- Existing role: `arn:aws:iam::891377055171:role/LabRole`.
- Read probes succeeded for SQS, DynamoDB, ECR, EKS, RDS, Lambda, and IAM.
- `terraform-state-891377055171-us-east-1` does not exist and no buckets were listed.
- `CpfValidatorTest` does not exist.

## Success Criteria

- Static tests reject the previous account ID and hardcoded backend values.
- PR jobs pass without AWS credentials or an existing backend.
- Manual jobs fail early with a clear message for a missing bucket, mismatched role account, expired credentials, or absent required secret.
- A second Terraform run uses the same remote state and produces no duplicate Lambda/RDS resources.
- Bootstrap and Alembic Jobs are idempotent and complete from inside EKS.
- OS and Billing connect only to their own databases; Execution uses DynamoDB.
