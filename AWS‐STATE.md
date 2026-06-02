# AWS State — GS2

> Atualizado em 2026-06-01. Leia este arquivo antes de qualquer tarefa que envolva infra AWS ou deploy.

---

## Conta AWS

| Campo | Valor |
|---|---|
| Account ID | `544785076353` |
| IAM User (CLI) | `gs2-dev` (ARN: `arn:aws:iam::544785076353:user/gs2-dev`) |
| Região padrão | `us-east-1` |

**Atenção:** O user `gs2-dev` tem a policy `gs2-policy` (least privilege) + `AdministratorAccess` temporária para setup. Após confirmar que tudo funciona, remover `AdministratorAccess` e manter apenas `gs2-policy`.

---

## Recursos provisionados

### S3
| Campo | Valor |
|---|---|
| Bucket | `satellite-images-gs2` |
| Acesso público | Bloqueado (todas as 4 flags) |
| Uso | Imagens de satélite capturadas pela EC2 + artefato de deploy da Lambda (`deploy/lambda_package.zip`) |

### DynamoDB
| Tabela | Partition Key | Sort Key | Uso |
|---|---|---|---|
| `iot` | `device_id` (S) | `timestamp` (S) | Leituras de sensor do ESP32 |
| `alerts` | `alert_type` (S) | `timestamp` (S) | Histórico de alertas de queimada/chuva |

Ambas em `PAY_PER_REQUEST` (sem capacidade provisionada).

### SNS
| Campo | Valor |
|---|---|
| Topic ARN | `arn:aws:sns:us-east-1:544785076353:rain-alerts` |
| Subscription | `efr4nca03@gmail.com` — **pendente de confirmação** (Enzo precisa clicar no e-mail) |

### Lambda
| Campo | Valor |
|---|---|
| Nome | `gs2-api` |
| ARN | `arn:aws:lambda:us-east-1:544785076353:function:gs2-api` |
| Runtime | Python 3.11 |
| Handler | `app.main.handler` (Mangum wrapping FastAPI) |
| Timeout | 30s |
| Memória | 512 MB |
| Pacote | Base API sem ultralytics/opencv (20 MB). ML/CV pesado → Lambda Layer futuro |

**Variáveis de ambiente configuradas na Lambda:**
```
ENVIRONMENT=production
S3_BUCKET_IMAGES=satellite-images-gs2
DYNAMODB_TABLE_IOT=iot
DYNAMODB_TABLE_ALERTS=alerts
SNS_TOPIC_ARN=arn:aws:sns:us-east-1:544785076353:rain-alerts
YOLO_MODEL_PATH=/tmp/yolov8_fire.pt
```

### API Gateway
| Campo | Valor |
|---|---|
| API ID | `qqnjq8qsmh` |
| Endpoint público | `https://qqnjq8qsmh.execute-api.us-east-1.amazonaws.com` |
| Tipo | HTTP API (v2) |
| Rota | `ANY /{proxy+}` → Lambda `gs2-api` |

Teste de sanidade:
```bash
curl https://qqnjq8qsmh.execute-api.us-east-1.amazonaws.com/health
# Esperado: {"status":"ok"}
```

### EC2
| Campo | Valor |
|---|---|
| Instance ID | `i-094ea88d84e7bcfaa` |
| Nome | `gs2-windows` |
| Tipo | `t3.micro` |
| SO | **Windows Server** |
| AMI | `ami-06d4892cdcf1d2cf7` (Windows Server, us-east-1) |
| IP público | `3.88.224.106` |
| Key pair | `gs2-key` — salvo em `C:\Users\lucas\.ssh\gs2-key.pem` (usada para obter senha do Administrator) |
| Security Group | `gs2-ec2-sg` (`sg-0eaf1b87b12478f57`) — RDP (3389) liberado para `131.196.78.106/32` |
| IAM Profile | `gs2-ec2-profile` → role `gs2-ec2-role` com `gs2-policy` |
| Uso | Captura de tela do Windy via browser + cron de screenshots para S3 |
| Public DNS | `ec2-3-88-224-106.compute-1.amazonaws.com`
| Username | `Administrator`
| Password | `WXTLRBkw.;6Tpz=wT2wC7E*Ud*408VlT`

Conexão RDP (Área de Trabalho Remota):
- **Computador:** `3.88.224.106`
- **Usuário:** `Administrator`
- **Senha:** obtida via AWS Console → EC2 → `i-094ea88d84e7bcfaa` → Actions → Security → Get Windows password → upload da `gs2-key.pem`

### S3 Trigger
Configurado: qualquer `.jpg` adicionado ao bucket `satellite-images-gs2` dispara automaticamente a Lambda `gs2-api`.

---

## IAM roles e policies

| Nome | Tipo | Anexada a | Permissões |
|---|---|---|---|
| `gs2-policy` | Policy customizada | `gs2-dev`, `gs2-lambda-role`, `gs2-ec2-role` | S3 (PutObject/GetObject/ListBucket), DynamoDB (PutItem/GetItem/Query/Scan em `iot` e `alerts`), SNS (Publish em `rain-alerts`), CloudWatch Logs |
| `gs2-lambda-role` | Role (Lambda) | Lambda `gs2-api` | `gs2-policy` + `AWSLambdaBasicExecutionRole` |
| `gs2-ec2-role` | Role (EC2) | EC2 `gs2-capture` via `gs2-ec2-profile` | `gs2-policy` |

---

## Arquivos locais relevantes

| Arquivo | Descrição |
|---|---|
| `src/.env.example` | Template com todas as variáveis necessárias |
| `src/requirements.txt` | Deps completas (dev + produção local) |
| `src/requirements-lambda.txt` | Deps mínimas para o pacote Lambda base (sem ultralytics/opencv/sklearn) |
| `src/lambda_package.zip` | Último pacote gerado (20 MB, gitignored) |
| `src/package/` | Diretório de build da Lambda (gitignored) |
| `C:\Users\lucas\.ssh\gs2-key.pem` | Chave SSH da EC2 (não commitar) |

---

## O que ainda falta fazer (não automação, trabalho do time)

| Responsável | Tarefa |
|---|---|
| Enzo | Confirmar e-mail do SNS em `efr4nca03@gmail.com` |
| Qualquer um | Remover `AdministratorAccess` do `gs2-dev` no IAM console após validar tudo |
| Lucas | Conectar via RDP na EC2 Windows (`3.88.224.106`), instalar Python/Chrome, configurar script de captura do Windy |
| Carol | Implementar `POST /cv/detect/fire` com YOLO (`src/app/routers/cv.py`) |
| Carol | Implementar `POST /ml/predict/agricultural-risk` (`src/app/routers/ml.py`) |
| Rodrigo | Implementar `POST /iot/readings` e `GET /iot/readings/latest` com boto3/DynamoDB (`src/app/routers/iot.py`) |
| Rodrigo | Firmware MicroPython para ESP32 (ou simulação no Wokwi) |

---

## Decisões técnicas tomadas durante o setup

| Decisão | Motivo |
|---|---|
| Lambda base sem ultralytics/sklearn/pandas/numpy | Pacote descomprimido excede 250 MB. Usar Lambda Layer futuro para CV/ML |
| Zip via S3 para deploy (não upload direto) | Upload direto limitado a 70 MB; pacote tinha 120 MB na primeira tentativa |
| `AWS_REGION` removido das env vars da Lambda | É variável reservada — Lambda injeta automaticamente |
| S3 precisa de `lambda:InvokeFunction` explícito antes do trigger | Sem essa permissão, `put-bucket-notification-configuration` retorna `InvalidArgument` |
| `AdministratorAccess` temporário no `gs2-dev` | `gs2-policy` tem apenas permissões de uso (não criação). Para o setup inicial foi necessário elevar temporariamente |
