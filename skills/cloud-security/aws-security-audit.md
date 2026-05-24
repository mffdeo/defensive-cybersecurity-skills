---
name: aws-security-audit
description: "Auditoria de segurança de ambientes AWS com ScoutSuite, AWS Config, Security Hub e checklist CIS AWS Foundations Benchmark"
category: cloud-security
level: avançado
license: CC-BY-4.0
version: 1.0
audit_status: APPROVED
---

# AWS Security Audit

## Objetivo

Executar auditoria de segurança de ambientes AWS identificando configurações incorretas, permissões excessivas e desvios dos benchmarks CIS AWS Foundations, usando ferramentas de análise read-only.

## Categoria

Cloud Security / Compliance

## Nível

Avançado

## Quando Usar

- Auditoria periódica de postura de segurança AWS
- Após mudanças arquiteturais significativas
- Antes de auditorias de compliance (SOC 2, PCI, ISO 27001)
- Em resposta a incidentes envolvendo AWS

## Quando NÃO Usar

- Em contas AWS de terceiros sem autorização do proprietário
- Com permissões que excedam read-only (a auditoria NÃO requer write)

## Pré-requisitos

- AWS CLI configurado com perfil read-only
- Python 3.8+, ScoutSuite instalado
- Permissões mínimas: SecurityAudit policy (gerenciada pela AWS)

## Procedimento Seguro

### Passo 1 — Configurar Credenciais Read-Only

```bash
# Criar profile de auditoria com permissões mínimas
aws configure --profile security-audit
# Use access key com política SecurityAudit (read-only)

# Verificar identidade
aws sts get-caller-identity --profile security-audit
```

### Passo 2 — ScoutSuite (auditoria multi-serviço)

```bash
pip install scoutsuite

# Executar auditoria (apenas leitura)
scout aws --profile security-audit \
          --report-dir ./audit-results \
          --no-browser

# Abrir relatório HTML
open audit-results/scoutsuite-report/scoutsuite-report.html
```

### Passo 3 — Checklist Rápido via AWS CLI

```bash
PROFILE="--profile security-audit"

# Verificar MFA na conta root
aws iam get-account-summary $PROFILE | grep AccountMFAEnabled

# Verificar rotation de access keys
aws iam generate-credential-report $PROFILE
aws iam get-credential-report $PROFILE \
    --query 'Content' --output text | base64 -d | \
    grep -v "^#" | awk -F',' '{print $1,$9,$10,$11,$14,$15}'

# Verificar bucket policies públicos
aws s3api list-buckets $PROFILE --query 'Buckets[].Name' --output text | \
    tr '\t' '\n' | while read bucket; do
        result=$(aws s3api get-bucket-acl $PROFILE --bucket "$bucket" 2>/dev/null \
                 | grep -c "AllUsers" || echo 0)
        [ "$result" -gt 0 ] && echo "PÚBLICO: $bucket"
    done

# Verificar security groups com 0.0.0.0/0
aws ec2 describe-security-groups $PROFILE \
    --query 'SecurityGroups[?IpPermissions[?IpRanges[?CidrIp==`0.0.0.0/0`]]].{ID:GroupId,Name:GroupName}' \
    --output table
```

### Passo 4 — AWS Security Hub

```bash
# Habilitar Security Hub (se não habilitado)
aws securityhub enable-security-hub $PROFILE \
    --enable-default-standards

# Verificar findings críticos
aws securityhub get-findings $PROFILE \
    --filters '{"SeverityLabel":[{"Value":"CRITICAL","Comparison":"EQUALS"}]}' \
    --query 'Findings[].{ID:Id,Title:Title,Description:Description}' \
    --output table
```

### Passo 5 — CloudTrail Verificação

```bash
# Verificar se CloudTrail está habilitado em todas as regiões
aws cloudtrail describe-trails $PROFILE \
    --query 'trailList[].{Name:Name,MultiRegion:IsMultiRegionTrail,LogStatus:LatestDeliveryTime}'

# Verificar log file validation
aws cloudtrail get-trail-status $PROFILE \
    --name default \
    --query '{Logging:IsLogging,ValidationEnabled:LatestDigestDeliveryTime}'
```

## Checklist de Segurança AWS

- [ ] MFA habilitado na conta root E para todos os usuários IAM admin
- [ ] Nenhum access key para conta root
- [ ] Access keys rotacionadas (< 90 dias)
- [ ] Nenhum bucket S3 público (exceto os intencionalmente públicos)
- [ ] Security Groups: sem 0.0.0.0/0 para portas admin (22, 3389, 5432, etc.)
- [ ] CloudTrail habilitado em todas as regiões
- [ ] Config habilitado com regras CIS
- [ ] GuardDuty habilitado
- [ ] Criptografia em repouso habilitada em EBS, RDS, S3

## Status de Curadoria

- **Segurança:** APPROVED
- **Licença:** REWRITTEN_ORIGINAL (baseado em CIS AWS Foundations Benchmark)
- **Publicação:** OK_FOR_PUBLIC_REPO

## Observações

Referências: CIS AWS Foundations Benchmark v3.0, AWS Security Hub docs, ScoutSuite docs.
