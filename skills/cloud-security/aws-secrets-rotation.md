---
name: aws-secrets-rotation
description: "Rotação automática de secrets em AWS Secrets Manager com Lambda, incluindo padrões para bancos RDS, credenciais de API e chaves de serviço"
category: cloud-security
level: avançado
license: CC-BY-4.0
version: 1.0
audit_status: APPROVED
---

# AWS Secrets Rotation

## Objetivo

Implementar rotação automática de credenciais no AWS Secrets Manager usando Lambda functions, garantindo que nenhuma credencial permaneça estática por mais de 30-90 dias.

## Categoria

Cloud Security / DevSecOps

## Nível

Avançado

## Quando Usar

- Ao configurar rotação automática de credenciais AWS
- Após compromisso de credentials (rotação imediata)
- Em compliance que exige rotação periódica (PCI DSS req. 8.2.4)

## Procedimento Seguro

### Passo 1 — Configurar Rotação de Credenciais RDS

```bash
# Criar secret para RDS
aws secretsmanager create-secret \
    --name "prod/myapp/rds-credentials" \
    --description "Credenciais RDS produção" \
    --secret-string '{
        "username": "app_user",
        "password": "senha-inicial-temporaria",
        "host": "mydb.cluster.us-east-1.rds.amazonaws.com",
        "port": 5432,
        "dbname": "myapp"
    }'

# Habilitar rotação automática (30 dias)
aws secretsmanager rotate-secret \
    --secret-id "prod/myapp/rds-credentials" \
    --rotation-rules '{"AutomaticallyAfterDays": 30}'
```

### Passo 2 — Lambda de Rotação para API Keys

```python
"""
Lambda para rotação de API keys de terceiros.
Esta Lambda é chamada pelo Secrets Manager no ciclo de rotação.
"""
import boto3
import json
import logging
import os
import requests

logger = logging.getLogger()
logger.setLevel(logging.INFO)

def lambda_handler(event, context):
    """Handler principal de rotação."""
    secret_id = event["SecretId"]
    token = event["ClientRequestToken"]
    step = event["Step"]
    
    client = boto3.client("secretsmanager")
    
    if step == "createSecret":
        _create_secret(client, secret_id, token)
    elif step == "setSecret":
        _set_secret(client, secret_id, token)
    elif step == "testSecret":
        _test_secret(client, secret_id, token)
    elif step == "finishSecret":
        _finish_secret(client, secret_id, token)

def _create_secret(client, secret_id, token):
    """Gerar nova credencial mas ainda não ativar."""
    try:
        client.get_secret_value(SecretId=secret_id, VersionStage="AWSPENDING")
        return  # já existe pending
    except client.exceptions.ResourceNotFoundException:
        pass
    
    # Gerar nova API key via API do serviço
    new_api_key = _generate_new_api_key()
    
    client.put_secret_value(
        SecretId=secret_id,
        ClientRequestToken=token,
        SecretString=json.dumps({"api_key": new_api_key}),
        VersionStages=["AWSPENDING"]
    )

def _generate_new_api_key() -> str:
    """Gerar nova API key no serviço externo."""
    import secrets
    return secrets.token_urlsafe(32)  # substituir por chamada real à API do serviço

def _test_secret(client, secret_id, token):
    """Verificar que a nova credencial funciona."""
    pending = client.get_secret_value(
        SecretId=secret_id, VersionStage="AWSPENDING"
    )
    pending_creds = json.loads(pending["SecretString"])
    
    # Testar nova credencial
    response = requests.get(
        "https://api.example.com/test",
        headers={"Authorization": f"Bearer {pending_creds['api_key']}"},
        timeout=10
    )
    response.raise_for_status()

def _finish_secret(client, secret_id, token):
    """Promover AWSPENDING para AWSCURRENT."""
    current = client.describe_secret(SecretId=secret_id)
    
    current_version = next(
        version for version, stages in current.get("VersionIdsToStages", {}).items()
        if "AWSCURRENT" in stages
    )
    
    client.update_secret_version_stage(
        SecretId=secret_id,
        VersionStage="AWSCURRENT",
        MoveToVersionId=token,
        RemoveFromVersionId=current_version
    )
```

### Passo 3 — Monitoramento de Rotação

```bash
# Verificar status de rotação
aws secretsmanager describe-secret \
    --secret-id "prod/myapp/rds-credentials" \
    --query '{
        LastRotated:LastRotatedDate,
        NextRotation:NextRotationDate,
        RotationEnabled:RotationEnabled
    }'

# Alertas via CloudWatch (rotação falhada)
aws cloudwatch put-metric-alarm \
    --alarm-name "SecretsRotationFailed" \
    --metric-name "SecretsRotation" \
    --namespace "AWS/SecretsManager" \
    --comparison-operator LessThanThreshold \
    --threshold 1 \
    --evaluation-periods 1 \
    --alarm-actions "arn:aws:sns:us-east-1:ACCOUNT:security-alerts"
```

## Checklist de Segurança

- [ ] Rotação automática habilitada para todos os secrets críticos
- [ ] Período de rotação <= 90 dias (PCI DSS: <= 90 dias)
- [ ] Lambda de rotação testada antes de habilitar
- [ ] Alerta CloudWatch para falhas de rotação
- [ ] Aplicação suporta múltiplas versões simultâneas (sem downtime)

## Status de Curadoria

- **Segurança:** APPROVED
- **Licença:** REWRITTEN_ORIGINAL (baseado em AWS Secrets Manager docs)
- **Publicação:** OK_FOR_PUBLIC_REPO
