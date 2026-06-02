# AWS State — GS2

> Gerado em 2026-06-01. Atualizado em 2026-06-02.
> **Agente: leia este arquivo inteiro antes de qualquer tarefa que envolva infra AWS, deploy ou código de CV/backend.**

---

## Notas críticas para agentes de IA

> Esta seção existe para evitar que um agente repita erros que já custaram tempo real neste projeto.
> Cada item é uma armadilha confirmada em produção.

### Ambiente de execução

- **Shell é PowerShell 5.x no Windows** — nunca use `&&` para encadear comandos; use `;` ou chamadas separadas.
- **`$` em strings PowerShell é interpolado** — ARNs com `$default` (API Gateway) ou nomes de log stream como `[$LATEST]` devem ser passados com aspas simples (`'...'`) ou o `$` escapado com crase (`` `$ ``). Passar em aspas duplas silenciosamente corrompe o valor.
- **`Out-File` no PowerShell gera UTF-8 com BOM** — o AWS CLI v1 rejeita JSONs com BOM. Para escrever arquivos JSON a serem lidos pelo CLI, use a ferramenta Write (que escreve UTF-8 sem BOM) e referencie com `file://caminho/absoluto`.
- **AWS CLI instalado é v1** — não suporta `--cli-binary-format`, `logs tail` nem outros flags exclusivos do CLI v2. Use `filter-log-events` para logs, não `tail`.

### Lambda — armadilhas confirmadas

- **Não é possível mudar `PackageType` (Zip → Image) em uma função existente** — é necessário deletar e recriar. Ao recriar com o mesmo nome, o ARN é preservado (S3 trigger e API Gateway não precisam ser reconfigurados), mas as resource-based policies são perdidas e precisam ser re-adicionadas.
- **Ao recriar a Lambda, re-adicionar TRÊS permissões:**
  1. S3: `aws lambda add-permission ... --principal s3.amazonaws.com --source-arn arn:aws:s3:::satellite-images-gs2`
  2. API Gateway (wildcard): `aws lambda add-permission ... --principal apigateway.amazonaws.com --source-arn "arn:aws:execute-api:us-east-1:544785076353:qqnjq8qsmh/*"`
  3. Forçar redeploy do API Gateway: `aws apigatewayv2 create-deployment --api-id qqnjq8qsmh --region us-east-1`
- **A notificação do S3 bucket sobrevive à deleção da Lambda** — ela aponta para o ARN da função (não para o ID interno), então se o nome for mantido, o trigger continua funcional sem reconfiguração.
- **`YOLO_MODEL_PATH` nas env vars é um caminho local legado** — a variável usada pelo código para o S3 é `YOLO_MODEL_S3_KEY`. Não confundir as duas.
- **Cold start do container pode levar 30–90s** — `Invoke-WebRequest` com `-TimeoutSec` no PowerShell 5.x não respeita o timeout corretamente em alguns casos; prefira `Invoke-RestMethod` ou invocação direta via `aws lambda invoke`.

### API Gateway — armadilhas confirmadas

- **A rota real é `$default` (não `/{proxy+}`)** — `ApiGatewayManaged: true` com `AutoDeploy: true`. Ao conceder permissão, usar `--source-arn ".../qqnjq8qsmh/*"` (wildcard) em vez de tentar escrever `$default` literalmente (o `$` é corrompido pelo shell).
- **Após deletar e recriar a Lambda, o API Gateway não redesenvolve automaticamente** mesmo que o ARN seja o mesmo — chamar `create-deployment` manualmente para forçar o redeploy.
- **Payload esperado pelo Mangum é HTTP API v2 (format 2.0)** — ao testar via `aws lambda invoke`, usar o schema completo com `version: "2.0"`, `routeKey`, `rawPath`, `requestContext.http.*`. Payloads incompletos fazem Mangum lançar `RuntimeError: adapter was unable to infer a handler`.

### Docker / ECR — armadilhas confirmadas

- **O Dockerfile usa `--no-deps` para `yolov5==7.0.13`** — a instalação normal puxa `scipy`, que tem build-dep em `numpy>=2.0`, que exige GCC >= 9.3. A imagem base Lambda (AL2) só tem GCC 7.3.1. Não remover o `--no-deps` sem testar antes.
- **`--index-url` (não `--extra-index-url`) bloqueia o PyPI** — torch deve ser instalado com `--extra-index-url https://download.pytorch.org/whl/cpu` para que numpy e outros deps ainda resolvam wheels do PyPI.
- **Após `docker build`, sempre executar `docker tag` novamente antes de `docker push`** — o push sem retag envia a imagem antiga (Docker compara por digest de layer e reutiliza a tag remota existente sem atualizar).
- **`docker push` empurra ~600 MB na primeira vez** — pode levar 10–20 minutos dependendo da conexão. Layers subsequentes são cacheadas no ECR e o push incremental é rápido (~10s).

### Checklist de deploy (ordem obrigatória)

```
1. Editar código em src/app/
2. docker build -t gs2-api:latest .             (dentro de src/)
3. docker tag gs2-api:latest <ECR_URI>:latest
4. docker push <ECR_URI>:latest
5. aws lambda update-function-code --function-name gs2-api --image-uri <ECR_URI>:latest --region us-east-1
6. Aguardar State: Active  (aws lambda get-function ...)
7. Testar: Invoke-RestMethod https://qqnjq8qsmh.execute-api.us-east-1.amazonaws.com/health
```

> Nunca pular o passo 3 (tag) após um novo build — é a armadilha mais fácil de esquecer.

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
| Uso | Imagens de satélite enviadas manualmente (upload via AWS CLI/Console) + artefato de deploy da Lambda (`deploy/lambda_package.zip`) |

### DynamoDB
| Tabela | Partition Key | Sort Key | Uso |
|---|---|---|---|
| `iot` | `device_id` (S) | `timestamp` (S) | Leituras de sensor do ESP32 |
| `alerts` | `alert_type` (S) | `timestamp` (S) | Histórico de alertas de tempestade/chuva |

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
| Package type | **Image** (container — `544785076353.dkr.ecr.us-east-1.amazonaws.com/gs2-api:latest`) |
| Handler | `app.main.handler` (Mangum wrapping FastAPI) |
| Timeout | 120s |
| Memória | 1024 MB |
| /tmp | 1024 MB |
| Imagem | `src/Dockerfile` — Python 3.11 Lambda base + torch CPU + yolov5 7.0.13 |

**Variáveis de ambiente configuradas na Lambda:**
```
ENVIRONMENT=production
S3_BUCKET_IMAGES=satellite-images-gs2
DYNAMODB_TABLE_IOT=iot
DYNAMODB_TABLE_ALERTS=alerts
SNS_TOPIC_ARN=arn:aws:sns:us-east-1:544785076353:rain-alerts
YOLO_MODEL_S3_KEY=models/best.pt
```

### ECR
| Campo | Valor |
|---|---|
| Repository | `gs2-api` |
| URI | `544785076353.dkr.ecr.us-east-1.amazonaws.com/gs2-api` |
| Tag | `latest` |

**Para redeploy após mudanças no código:**
```bash
cd src/
docker build -t gs2-api:latest .
docker tag gs2-api:latest 544785076353.dkr.ecr.us-east-1.amazonaws.com/gs2-api:latest
docker push 544785076353.dkr.ecr.us-east-1.amazonaws.com/gs2-api:latest
aws lambda update-function-code --function-name gs2-api \
  --image-uri 544785076353.dkr.ecr.us-east-1.amazonaws.com/gs2-api:latest \
  --region us-east-1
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


### S3 Trigger
Configurado: qualquer `.jpg` adicionado ao bucket `satellite-images-gs2` dispara automaticamente a Lambda `gs2-api`.

**Como enviar uma imagem para disparar o pipeline:**
```bash
# Salve um screenshot do Windy.com localmente, depois:
aws s3 cp screenshot.jpg s3://satellite-images-gs2/screenshots/screenshot.jpg \
  --region us-east-1 \
  --content-type "image/jpeg"
```
O upload dispara a Lambda automaticamente via S3 trigger — não é necessária nenhuma outra ação.

---

## IAM roles e policies

| Nome | Tipo | Anexada a | Permissões |
|---|---|---|---|
| `gs2-policy` | Policy customizada | `gs2-dev`, `gs2-lambda-role` | S3 (PutObject/GetObject/ListBucket), DynamoDB (PutItem/GetItem/Query/Scan em `iot` e `alerts`), SNS (Publish em `rain-alerts`), CloudWatch Logs |
| `gs2-lambda-role` | Role (Lambda) | Lambda `gs2-api` | `gs2-policy` + `AWSLambdaBasicExecutionRole` |

---

## Arquivos locais relevantes

| Arquivo | Descrição |
|---|---|
| `src/.env.example` | Template com todas as variáveis necessárias |
| `src/requirements.txt` | Deps completas (dev + produção local) |
| `src/requirements-lambda.txt` | Deps mínimas para o pacote Lambda base (sem ultralytics/opencv/sklearn) |
| `src/lambda_package.zip` | Último pacote gerado (20 MB, gitignored) |
| `src/package/` | Diretório de build da Lambda (gitignored) |

---

## O que ainda falta fazer (não automação, trabalho do time)

| Responsável | Tarefa |
|---|---|
| ~~Enzo~~ | Confirmar e-mail do SNS em `efr4nca03@gmail.com` |
| Qualquer um | Remover `AdministratorAccess` do `gs2-dev` no IAM console após validar tudo |
| ~~Carol~~ ✅ | `process_s3_image()` implementado — download S3 + yolov5 inference + SNS alert + DynamoDB |
| Carol | Implementar `POST /ml/predict/agricultural-risk` (`src/app/routers/ml.py`) |
| Rodrigo | Implementar `POST /iot/readings` e `GET /iot/readings/latest` com boto3/DynamoDB (`src/app/routers/iot.py`) |
| Rodrigo | Firmware MicroPython para ESP32 (ou simulação no Wokwi) |

---

## Decisões técnicas tomadas durante o setup

| Decisão | Motivo |
|---|---|
| Lambda migrada de Zip para Container Image | torch+yolov5 ~700 MB instalados — inviável como Zip. Container image (ECR) sem limite de tamanho |
| Zip via S3 para deploy (não upload direto) | Válido para pacotes < 250 MB; substituído por container image para o deploy principal |
| `AWS_REGION` removido das env vars da Lambda | É variável reservada — Lambda injeta automaticamente |
| S3 precisa de `lambda:InvokeFunction` explícito antes do trigger | Sem essa permissão, `put-bucket-notification-configuration` retorna `InvalidArgument` |
| `AdministratorAccess` temporário no `gs2-dev` | `gs2-policy` tem apenas permissões de uso (não criação). Para o setup inicial foi necessário elevar temporariamente |
| EC2 removido do projeto | Custo do EBS inviável para POC. Novo fluxo: upload manual de screenshot para S3 → S3 trigger → Lambda. `gs2-ec2-role` e `gs2-ec2-profile` foram deletados do IAM. |
