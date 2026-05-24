---
name: incident-response-smart-fix
description: "Automação inteligente de resposta a incidentes: triagem automática, enriquecimento de alertas, contenção automatizada e integração com SIEM/SOAR"
category: incident-response
level: avançado
license: CC-BY-4.0
version: 1.0
audit_status: APPROVED
---

# Incident Response Smart Fix

## Objetivo

Automatizar fases da resposta a incidentes usando SOAR, scripts de contenção automática e enriquecimento de alertas com threat intelligence, reduzindo MTTD e MTTR.

## Categoria

Incident Response / DevSecOps

## Nível

Avançado

## Quando Usar

- Ao implementar capacidade de SOAR (Security Orchestration, Automation and Response)
- Ao automatizar containment de incidentes de baixa severidade
- Ao integrar múltiplas ferramentas de segurança

## Procedimento Seguro

### Automação 1 — Triagem de Alertas de Login Suspeito

```python
"""
Workflow de triagem automática para alerta de login suspeito
Não executar automaticamente ações destrutivas sem aprovação humana
"""
import boto3
import requests
from datetime import datetime

def enrich_alert(alert: dict) -> dict:
    """Enriquecer alerta com threat intelligence e contexto."""
    ip = alert.get("source_ip")
    
    # Verificar reputação do IP (read-only)
    enriched = {
        **alert,
        "timestamp": datetime.utcnow().isoformat(),
        "enrichment": {}
    }
    
    # AbuseIPDB lookup (somente leitura)
    if ip:
        headers = {"Key": "API_KEY_FROM_ENV", "Accept": "application/json"}
        resp = requests.get(
            f"https://api.abuseipdb.com/api/v2/check?ipAddress={ip}&maxAgeInDays=90",
            headers=headers, timeout=10
        )
        if resp.ok:
            enriched["enrichment"]["abuseipdb"] = resp.json().get("data", {})
    
    return enriched

def auto_contain_if_safe(enriched_alert: dict) -> dict:
    """
    Contenção automática APENAS para casos de alto risco e baixo impacto.
    Requer aprovação humana para ações de impacto médio/alto.
    """
    score = enriched_alert.get("enrichment", {}).get("abuseipdb", {}).get("abuseConfidenceScore", 0)
    
    actions = []
    if score >= 90:
        # Auto-bloquear IP com score muito alto (ação reversível)
        actions.append({
            "action": "block_ip",
            "ip": enriched_alert["source_ip"],
            "reason": f"AbuseIPDB score: {score}",
            "reversible": True,
            "requires_approval": False
        })
    elif score >= 50:
        # Requerer aprovação humana para score médio
        actions.append({
            "action": "notify_security_team",
            "message": f"Suspicious login from IP {enriched_alert['source_ip']} (score: {score})",
            "requires_approval": True
        })
    
    return {**enriched_alert, "recommended_actions": actions}
```

### Automação 2 — Contenção de Host Comprometido (com aprovação)

```python
def quarantine_host(instance_id: str, approver: str, ticket_id: str) -> dict:
    """
    Isolar instância EC2 comprometida.
    REQUER aprovação explícita documentada antes de executar.
    """
    if not approver or not ticket_id:
        raise ValueError("Aprovação e ticket obrigatórios para quarentena")
    
    ec2 = boto3.client("ec2")
    
    # 1. Aplicar security group de quarentena (bloqueia tudo exceto SOC)
    ec2.modify_instance_attribute(
        InstanceId=instance_id,
        Groups=["sg-quarantine-id"]  # SG que só permite SOC
    )
    
    # 2. Tirar snapshot para evidência forense
    volumes = ec2.describe_instances(InstanceIds=[instance_id])
    # ... snapshot logic
    
    return {
        "action": "host_quarantined",
        "instance_id": instance_id,
        "approved_by": approver,
        "ticket": ticket_id,
        "timestamp": datetime.utcnow().isoformat(),
        "reversible": True
    }
```

### Automação 3 — Notificação e Escalação

```python
def escalate_incident(incident: dict, severity: str) -> None:
    """Escalar incidente via PagerDuty/Slack baseado em severidade."""
    import os
    
    webhook_url = os.environ["SLACK_WEBHOOK_URL"]  # de variável de ambiente, nunca hardcoded
    
    color = {"critical": "danger", "high": "warning", "medium": "good"}[severity]
    
    message = {
        "attachments": [{
            "color": color,
            "title": f"Incidente de Segurança — {severity.upper()}",
            "text": incident.get("description", ""),
            "fields": [
                {"title": "Ticket", "value": incident.get("ticket_id"), "short": True},
                {"title": "Assigned", "value": incident.get("assignee", "TBD"), "short": True}
            ]
        }]
    }
    
    requests.post(webhook_url, json=message, timeout=10)
```

## Checklist de Automação IR

- [ ] Playbooks documentados antes de automatizar
- [ ] Contenção automática apenas para ações reversíveis
- [ ] Aprovação humana obrigatória para ações de impacto médio/alto
- [ ] Logging completo de todas as ações automáticas
- [ ] Rollback testado para cada ação automática
- [ ] Alertas de falha da automação definidos

## Status de Curadoria

- **Segurança:** APPROVED
- **Licença:** REWRITTEN_ORIGINAL (automação IR baseada em padrões SOAR)
- **Publicação:** OK_FOR_PUBLIC_REPO
