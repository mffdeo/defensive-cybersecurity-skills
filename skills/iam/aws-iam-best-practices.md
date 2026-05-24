---
name: aws-iam-best-practices
description: "Boas práticas defensivas de IAM AWS: menor privilégio, MFA, service control policies, condições de policy e auditoria de permissões excessivas"
category: iam
level: avançado
license: CC-BY-4.0
version: 1.0
audit_status: APPROVED
---

# AWS IAM Best Practices

## Objetivo

Implementar controles de identidade e acesso AWS seguros aplicando princípio de menor privilégio, MFA obrigatório, Service Control Policies e auditoria regular de permissões.

## Categoria

IAM / Cloud Security

## Nível

Avançado

## Quando Usar

- Ao configurar novas contas AWS
- Ao revisar postura IAM de contas existentes
- Ao onboarding de novos usuários/serviços AWS

## Procedimento Seguro

### Princípio 1 — Conta Root

```bash
# Nunca usar conta root para operações diárias
# Proteger com MFA hardware (YubiKey ou dispositivo físico)
# Remover access keys da conta root

aws iam delete-access-key \
    --access-key-id <ROOT_KEY_ID>  # eliminar access keys da root

# Verificar se root tem access keys (deve retornar vazio)
aws iam get-account-summary \
    --query 'SummaryMap.AccountAccessKeysPresent'
# Esperado: 0
```

### Princípio 2 — Usuários IAM com MFA

```bash
# Criar grupo com política de MFA obrigatório
aws iam create-group --group-name RequireMFA

# Anexar política que nega tudo se não tiver MFA
cat > require-mfa-policy.json << 'EOF'
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Sid": "DenyWithoutMFA",
            "Effect": "Deny",
            "NotAction": [
                "iam:GetUser",
                "iam:CreateVirtualMFADevice",
                "iam:EnableMFADevice",
                "iam:ListMFADevices",
                "sts:GetSessionToken"
            ],
            "Resource": "*",
            "Condition": {
                "BoolIfExists": {
                    "aws:MultiFactorAuthPresent": "false"
                }
            }
        }
    ]
}
EOF

aws iam create-policy --policy-name RequireMFA --policy-document file://require-mfa-policy.json
aws iam attach-group-policy --group-name RequireMFA --policy-arn <ARN>
```

### Princípio 3 — Roles para Serviços (sem Access Keys hardcoded)

```python
# ERRADO — access key hardcoded
import boto3
client = boto3.client(
    's3',
    aws_access_key_id='AKIA...',
    aws_secret_access_key='secret'
)

# CORRETO — usar IAM Role (credenciais automáticas)
import boto3
client = boto3.client('s3')  # usa role da instância EC2/Lambda/ECS automaticamente
```

### Princípio 4 — Condições de Policy

```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Effect": "Allow",
            "Action": "s3:GetObject",
            "Resource": "arn:aws:s3:::my-bucket/*",
            "Condition": {
                "StringEquals": {
                    "aws:RequestedRegion": "us-east-1"
                },
                "IpAddress": {
                    "aws:SourceIp": ["10.0.0.0/8", "172.16.0.0/12"]
                },
                "Bool": {
                    "aws:SecureTransport": "true"
                }
            }
        }
    ]
}
```

### Princípio 5 — Auditoria de Permissões

```bash
# Gerar credential report
aws iam generate-credential-report
aws iam get-credential-report --output text --query Content | base64 -d

# Verificar Access Advisor (permissões não usadas)
aws iam get-service-last-accessed-details \
    --job-id $(aws iam generate-service-last-accessed-details \
               --arn arn:aws:iam::ACCOUNT:user/username \
               --query JobId --output text)

# IAM Access Analyzer — identificar acesso externo não intencional
aws accessanalyzer create-analyzer \
    --analyzer-name my-account-analyzer \
    --type ACCOUNT
```

## Checklist IAM AWS

- [ ] Nenhum access key da conta root
- [ ] MFA habilitado em todos os usuários IAM com acesso ao console
- [ ] Nenhum access key com mais de 90 dias de idade
- [ ] Permissões revisadas com Access Advisor (remover não usadas)
- [ ] Serviços usando IAM Roles (não hardcode de credentials)
- [ ] IAM Access Analyzer habilitado
- [ ] Service Control Policies configuradas em AWS Organizations

## Status de Curadoria

- **Segurança:** APPROVED
- **Licença:** REWRITTEN_ORIGINAL (baseado em AWS IAM Best Practices, CIS AWS Benchmark)
- **Publicação:** OK_FOR_PUBLIC_REPO
