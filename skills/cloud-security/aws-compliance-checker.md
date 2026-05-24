---
name: aws-compliance-checker
description: "Verificação automatizada de conformidade de ambientes AWS contra CIS Benchmarks com AWS Config, Security Hub e scripts de verificação read-only"
category: cloud-security
level: avançado
license: CC-BY-4.0
version: 1.0
audit_status: APPROVED
---

# AWS Compliance Checker

## Objetivo

Verificar automaticamente conformidade de ambientes AWS contra CIS AWS Foundations Benchmark usando AWS Config, Security Hub e verificações programáticas read-only, gerando relatório de conformidade.

## Categoria

Cloud Security / Compliance

## Nível

Avançado

## Quando Usar

- Verificação periódica de conformidade AWS
- Antes de auditorias SOC 2, PCI, ISO 27001
- Após mudanças significativas na infraestrutura AWS

## Quando NÃO Usar

- Em contas de terceiros sem autorização do proprietário

## Pré-requisitos

- Credenciais com SecurityAudit policy (read-only)
- Python 3.8+, boto3 instalado
- AWS Config habilitado na conta

## Procedimento Seguro

### Passo 1 — Habilitar AWS Config

```bash
PROFILE="--profile security-audit"
REGION="us-east-1"

# Verificar se Config está ativo
aws configservice describe-configuration-recorders $PROFILE --region $REGION

# Ativar regras CIS AWS Foundations
aws configservice put-config-rule $PROFILE \
    --config-rule '{
        "ConfigRuleName": "mfa-enabled-for-iam-console-access",
        "Source": {
            "Owner": "AWS",
            "SourceIdentifier": "MFA_ENABLED_FOR_IAM_CONSOLE_ACCESS"
        }
    }'
```

### Passo 2 — Script de Verificação Read-Only

```python
"""
AWS Compliance Checker — CIS AWS Foundations Benchmark
Apenas leitura — não modifica nenhum recurso
"""
import boto3
import json
from typing import dict

def check_cis_1_1_root_mfa(session: boto3.Session) -> dict:
    """CIS 1.1 — MFA habilitado para conta root."""
    iam = session.client("iam")
    summary = iam.get_account_summary()["SummaryMap"]
    
    compliant = summary.get("AccountMFAEnabled", 0) == 1
    return {
        "control": "CIS 1.1",
        "description": "MFA habilitado para conta root",
        "status": "PASS" if compliant else "FAIL",
        "detail": f"AccountMFAEnabled: {summary.get('AccountMFAEnabled', 0)}"
    }

def check_cis_1_4_access_keys_rotation(session: boto3.Session) -> list:
    """CIS 1.4 — Access keys não usadas por mais de 90 dias."""
    import csv, io
    from datetime import datetime, timezone
    
    iam = session.client("iam")
    iam.generate_credential_report()
    report = iam.get_credential_report()
    
    content = csv.DictReader(io.StringIO(report["Content"].decode("utf-8")))
    results = []
    
    for row in content:
        for key_num in ["1", "2"]:
            active = row.get(f"access_key_{key_num}_active") == "true"
            last_used = row.get(f"access_key_{key_num}_last_used_date", "N/A")
            
            if active and last_used != "N/A" and last_used != "no_information":
                last_date = datetime.fromisoformat(last_used.replace("Z", "+00:00"))
                age_days = (datetime.now(timezone.utc) - last_date).days
                
                if age_days > 90:
                    results.append({
                        "control": "CIS 1.4",
                        "user": row["user"],
                        "key": key_num,
                        "status": "FAIL",
                        "detail": f"Key {key_num} não usada há {age_days} dias"
                    })
    
    return results

def check_cis_2_1_cloudtrail_all_regions(session: boto3.Session) -> dict:
    """CIS 2.1 — CloudTrail habilitado em todas as regiões."""
    ct = session.client("cloudtrail")
    trails = ct.describe_trails(includeShadowTrails=False)["trailList"]
    
    multi_region = any(t.get("IsMultiRegionTrail", False) for t in trails)
    logging_enabled = any(
        ct.get_trail_status(Name=t["TrailARN"]).get("IsLogging", False)
        for t in trails
    )
    
    return {
        "control": "CIS 2.1",
        "description": "CloudTrail multi-region habilitado e ativo",
        "status": "PASS" if (multi_region and logging_enabled) else "FAIL",
        "detail": f"MultiRegion: {multi_region}, Logging: {logging_enabled}"
    }

if __name__ == "__main__":
    session = boto3.Session(profile_name="security-audit")
    results = [
        check_cis_1_1_root_mfa(session),
        check_cis_2_1_cloudtrail_all_regions(session),
    ]
    results.extend(check_cis_1_4_access_keys_rotation(session))
    
    for r in results:
        status_emoji = "✅" if r["status"] == "PASS" else "❌"
        print(f"{status_emoji} {r['control']}: {r['description']} — {r['detail']}")
```

## Checklist de Compliance AWS

- [ ] CIS 1.1: MFA conta root habilitado
- [ ] CIS 1.4: Access keys rotacionadas (< 90 dias)
- [ ] CIS 1.14: Hardware MFA para conta root
- [ ] CIS 2.1: CloudTrail multi-region habilitado
- [ ] CIS 2.2: Validação de log files CloudTrail habilitada
- [ ] CIS 2.3: S3 bucket CloudTrail não público
- [ ] CIS 3.x: Alertas de métricas configurados
- [ ] CIS 4.x: Security groups sem acesso irrestrito

## Status de Curadoria

- **Segurança:** APPROVED
- **Licença:** REWRITTEN_ORIGINAL (CIS Benchmarks são de uso público com registro)
- **Publicação:** OK_FOR_PUBLIC_REPO
