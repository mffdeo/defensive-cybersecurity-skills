---
name: security-scanning-security-sast
description: "Integração e operação de ferramentas SAST no ciclo de desenvolvimento: Semgrep, CodeQL, Bandit com gestão de resultados, triage e métricas de dívida técnica de segurança"
category: devsecops
level: intermediário
license: CC-BY-4.0
version: 1.0
audit_status: APPROVED
---

# Security SAST — Static Analysis Operations

## Objetivo

Operar ferramentas SAST de forma eficiente: configurar regras customizadas, triar resultados, gerenciar falsos positivos, e medir redução de dívida técnica de segurança ao longo do tempo.

## Categoria

DevSecOps / SAST Operations

## Nível

Intermediário

## Quando Usar

- Após configuração inicial de SAST (ver skill sast-configuration)
- Para otimizar relação sinal/ruído de ferramentas SAST
- Para criar regras customizadas para padrões específicos do projeto

## Procedimento Seguro

### Regras Customizadas Semgrep

```yaml
# rules/custom-security.yaml — regras específicas do projeto
rules:
  - id: django-raw-query
    pattern: $MODEL.objects.raw(...)
    message: "raw() pode ser vulnerável a SQL injection — verifique se parâmetros são binding"
    languages: [python]
    severity: WARNING
    
  - id: hardcoded-api-key
    patterns:
      - pattern: |
          $KEY = "sk-..."
      - pattern: |
          API_KEY = "..."
    message: "Possível API key hardcoded — usar variável de ambiente ou secrets manager"
    languages: [python, javascript, typescript]
    severity: ERROR
    
  - id: unsafe-yaml-load
    pattern: yaml.load(...)
    fix: yaml.safe_load(...)
    message: "yaml.load() é inseguro — usar yaml.safe_load()"
    languages: [python]
    severity: ERROR
```

### Gestão de Falsos Positivos

```bash
# Semgrep — baseline e comparação
semgrep --config p/security-audit \
        --baseline-commit main \
        --output results.sarif \
        --sarif

# Listar apenas novos findings (vs baseline)
# Findings em main são dívida técnica existente
# Findings novos devem bloquear o PR

# Suprimir falso positivo com justificativa
# no Python:
unsafe_call()  # nosemgrep: rule-id -- justificativa: este dado vem de fonte confiável X

# Em YAML de exclusão
paths:
  ignore:
    - tests/
    - "*_test.py"
    - "*.test.ts"
```

### Métricas de Segurança SAST

```python
"""
Script para calcular métricas de dívida técnica de segurança
a partir de resultados SARIF do SAST.
"""
import json
from collections import Counter

def analyze_sarif(sarif_file: str) -> dict:
    with open(sarif_file) as f:
        data = json.load(f)
    
    findings = []
    for run in data.get("runs", []):
        for result in run.get("results", []):
            findings.append({
                "rule_id": result.get("ruleId"),
                "severity": result.get("level", "warning"),
                "file": result.get("locations", [{}])[0]
                        .get("physicalLocation", {})
                        .get("artifactLocation", {})
                        .get("uri", "unknown")
            })
    
    by_severity = Counter(f["severity"] for f in findings)
    by_rule = Counter(f["rule_id"] for f in findings)
    
    return {
        "total": len(findings),
        "by_severity": dict(by_severity),
        "top_rules": by_rule.most_common(5)
    }

metrics = analyze_sarif("semgrep.sarif")
print(f"Total findings: {metrics['total']}")
print(f"Por severidade: {metrics['by_severity']}")
print(f"Top 5 regras: {metrics['top_rules']}")
```

## Checklist de Operações SAST

- [ ] Regras customizadas para padrões de risco do projeto
- [ ] Falsos positivos documentados (não apenas suprimidos)
- [ ] Baseline configurado — novos findings bloqueiam PR
- [ ] Métricas de dívida técnica mensuradas mensalmente
- [ ] Findings críticos têm SLA definido (ex: crítico = 7 dias)

## Status de Curadoria

- **Segurança:** APPROVED
- **Licença:** REWRITTEN_ORIGINAL
- **Publicação:** OK_FOR_PUBLIC_REPO
