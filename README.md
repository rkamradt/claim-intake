# claim-intake

Serverless insurance claim ingestion and AI extraction pipeline, built entirely on
LocalStack as a hands-on AWS serverless learning project.

A user uploads a claim document → an AI extracts structured fields → code verifies
the AI's output → valid records are stored in DynamoDB.

```
POST /uploads  →  presigned S3 URL
                        │
               S3 event notification
                        ↓
              Lambda: extract  (Python 3.12)
              Calls Anthropic API → structured JSON
                        │
                      SQS
                        ↓
              Lambda: verify + store
              Checks fields, sums, dates
                        │
              ┌─────────┴──────────┐
           accepted            needs_review
          DynamoDB              DynamoDB + SQS
                        │
              EventBridge (schedule)
                        ↓
              Lambda: reconcile
              Reports gaps + DLQ depth
```

**All infrastructure is defined in `template.yaml` (AWS SAM).  
No real AWS account is used.**

---

## Architecture diagram

```mermaid
graph TD
    User -->|POST /uploads| APIGW[API Gateway]
    User -->|GET /claims/id| APIGW
    User -->|GET /health| APIGW
    APIGW --> UploadFn[Lambda: upload handler]
    APIGW --> GetFn[Lambda: get claim]
    APIGW --> HealthFn[Lambda: health]
    UploadFn -->|presigned URL| S3[(S3 bucket)]
    S3 -->|event notification| ExtractFn[Lambda: extract]
    ExtractFn -->|Anthropic API| AI[Anthropic Claude]
    ExtractFn --> SQS[(SQS: extract queue)]
    SQS --> VerifyFn[Lambda: verify + store]
    VerifyFn -->|accepted| DDB[(DynamoDB)]
    VerifyFn -->|needs_review| ReviewQ[(SQS: needs-review)]
    ReviewQ --> DDB
    SQS -->|after 3 fails| DLQ[(SQS: DLQ)]
    EB[EventBridge schedule] --> ReconcileFn[Lambda: reconcile]
    ReconcileFn --> S3
    ReconcileFn --> DDB
    ReconcileFn --> DLQ
```

---

## Running locally

### Prerequisites

- Docker
- Python 3.12
- `pip install aws-sam-cli-local` (installs both `samlocal` and `awslocal`)
- LocalStack running: either port-forwarded from K3s or started locally with Docker

```bash
# Port-forward from the cluster
kubectl port-forward -n localstack svc/localstack 4566:4566

# Or start locally (requires LocalStack auth token)
LOCALSTACK_AUTH_TOKEN=<token> docker run -p 4566:4566 localstack/localstack:4.4
```

### Configure dummy credentials

LocalStack accepts any non-empty credentials:

```bash
export AWS_ACCESS_KEY_ID=test
export AWS_SECRET_ACCESS_KEY=test
export AWS_DEFAULT_REGION=us-east-1
export AWS_ENDPOINT_URL=http://localhost:4566
```

### Deploy

```bash
samlocal build
samlocal deploy \
  --stack-name claim-intake \
  --resolve-s3 \
  --no-confirm-changeset \
  --parameter-overrides AnthropicApiKey=mock UseRealAI=false
```

### Get the API URL

LocalStack API Gateway uses path-based routing, not the domain in CloudFormation Outputs.
Retrieve the API ID via CloudFormation:

```bash
API_ID=$(aws cloudformation describe-stack-resource \
  --stack-name claim-intake \
  --logical-resource-id ClaimIntakeApi \
  --query 'StackResourceDetail.PhysicalResourceId' \
  --output text)

API_URL="http://localhost:4566/restapis/${API_ID}/v1/_user_request_"
```

### Hit the health endpoint

```bash
curl "${API_URL}/health"
# {"status": "ok", "service": "claim-intake"}
```

### Upload a sample claim

```bash
# Get a presigned upload URL
RESP=$(curl -s -X POST "${API_URL}/uploads" \
  -H 'Content-Type: application/json' \
  -d '{"filename": "clean_claim.txt"}')
UPLOAD_URL=$(echo "$RESP" | python3 -c "import sys,json; print(json.load(sys.stdin)['upload_url'])")
S3_KEY=$(echo "$RESP" | python3 -c "import sys,json; print(json.load(sys.stdin)['s3_key'])")

# Upload the file and capture ETag
ETAG=$(curl -s -D - -X PUT "$UPLOAD_URL" \
  -H 'Content-Type: text/plain' \
  --data-binary @sample_data/clean_claim.txt | grep -i etag | awk '{print $2}' | tr -d '"' | tr -d '\r')

# Compute idempotency key
CLAIM_ID=$(python3 -c "
import hashlib; s='${S3_KEY}:${ETAG}'
print(hashlib.sha256(s.encode()).hexdigest()[:32])
")

# Poll for the result
sleep 5
curl "${API_URL}/claims/${CLAIM_ID}" | python3 -m json.tool
```

### Real-AI mode

Pass `UseRealAI=true` and a real `AnthropicApiKey`:

```bash
samlocal deploy \
  --stack-name claim-intake \
  --resolve-s3 \
  --no-confirm-changeset \
  --parameter-overrides AnthropicApiKey=<your-key> UseRealAI=true
```

The extract Lambda will call `claude-haiku-4-5-20251001` for each upload.
Mock mode is used for all CI runs.

---

## Running tests

```bash
pip install -e ".[dev]"
pytest tests/unit -v

# E2E requires LocalStack running and the stack deployed
API_URL=http://localhost:4566/restapis/<api-id>/v1/_user_request_ \
pytest tests/e2e -v
```

---

## CI

Every push/PR runs:
1. **AI gate** — gitleaks + kube-linter + Claude diff review
2. **SAM CI** — spins up throwaway LocalStack, `samlocal deploy`, smoke test, unit + e2e tests

Anthropic calls are mocked in CI (`USE_REAL_AI=false`). CI is free and repeatable.

On merge to main: builds `Dockerfile` → pushes to GHCR → ArgoCD PostSync Job deploys
the stack to the persistent LocalStack in the K3s cluster (see [LEARNING.md](LEARNING.md) PR 5).

---

## Design decisions

**Why SQS between extract and verify?**  
Decoupling. The extract Lambda can finish and return before verify runs. If verify
fails (or the service is under load), the message stays in SQS and is retried
automatically. Without the queue, a verify crash loses the extracted data.

**Why is verification code, not another AI call?**  
Determinism. Business rules (amounts sum to total, date isn't in the future) have
exact answers. An AI call adds latency, cost, and nondeterminism to a check that
a few lines of Python can answer with certainty. Reserve AI for tasks where the
answer isn't computable.

**How idempotency works (and why it matters in interviews)**  
See [LEARNING.md](LEARNING.md) — PR 3 section.

**How the DLQ protects the pipeline**  
See [LEARNING.md](LEARNING.md) — PR 4 section.

---

## Repository structure

```
claim-intake/
├── template.yaml          # AWS SAM — single source of truth for all infra
├── Dockerfile             # multi-stage: sam build → deploy image (PR 5)
├── deploy.sh              # entrypoint: waits for LocalStack, runs samlocal deploy
├── lambdas/
│   ├── health/            # GET /health
│   ├── upload/            # POST /uploads — returns presigned S3 PUT URL
│   ├── claim/             # GET /claims/{id} — reads DynamoDB
│   ├── extract/           # S3 trigger → Anthropic → SQS  (PR 2)
│   ├── verify/            # SQS → DynamoDB                (PR 3)
│   └── reconcile/         # EventBridge schedule          (PR 4)
├── tests/
│   ├── unit/              # pytest: verify rules, idempotency, parsing, reconcile
│   └── e2e/               # pytest: full upload → assert final state
├── sample_data/           # synthetic claim documents for testing
├── LEARNING.md            # running serverless explainer (one section per PR)
└── README.md
```
