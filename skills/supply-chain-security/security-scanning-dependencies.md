---
name: security-scanning-security-dependencies
description: "Integração de SCA (Software Composition Analysis) em CI/CD: detecção de CVEs em dependências, geração de SBOM e políticas de bloqueio por severidade"
category: supply-chain-security
level: intermediário
license: CC-BY-4.0
version: 1.0
audit_status: APPROVED
---

# Security Scanning — Dependencies (SCA)

## Objetivo

Integrar análise de composição de software (SCA) em pipelines CI/CD para detectar automaticamente CVEs em dependências, bloquear deploys com vulnerabilidades críticas e manter visibilidade contínua da postura de segurança das dependências.

## Categoria

Supply Chain Security / DevSecOps

## Nível

Intermediário

## Procedimento Seguro

### Integração no GitHub Actions

```yaml
name: Dependency Security Scan
on:
  push:
    branches: [main]
  pull_request:
  schedule:
    - cron: '0 8 * * 1'  # segunda-feira 8h

jobs:
  sca:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      
      # Python — pip-audit
      - name: pip-audit
        run: |
          pip install pip-audit
          pip-audit --requirement requirements.txt \
                    --format cyclonedx-json \
                    --output sbom.json \
                    --vulnerability-service pypi \
                    --fail-on-cvss 7.0
      
      # Node.js — better-npm-audit
      - name: npm-audit
        run: |
          npm install -g better-npm-audit
          better-npm-audit audit --level high
      
      # Multi-language — Grype (offline capable)
      - name: grype
        uses: anchore/scan-action@v3
        with:
          path: "."
          fail-build: true
          severity-cutoff: high
      
      # Upload SARIF para GitHub Security tab
      - uses: github/codeql-action/upload-sarif@v3
        if: always()
        with:
          sarif_file: ${{ steps.grype.outputs.sarif }}
```

### Política de Bloqueio por Severidade

```yaml
# .github/security-policy.yml (custom)
dependency_scan:
  block_on:
    cvss_score: 7.0        # >= 7.0 bloqueia o PR
    severity: ["high", "critical"]
  
  exceptions:
    # CVE temporariamente aceito até próxima release da dependência
    - cve: "CVE-2024-XXXXX"
      package: "some-package"
      reason: "Fix não disponível — monitorando próxima release"
      expires: "2026-08-01"
      approved_by: "security-team"
```

### Dashboard de Dependências Vulneráveis

```bash
# Listar todas as dependências com CVEs por severidade
pip-audit --requirement requirements.txt --format columns

# Grype — verificar imagem Docker
grype myapp:latest --fail-on high

# SBOM completo para auditoria
syft dir:. -o cyclonedx-json=sbom.json
```

## Checklist de Segurança

- [ ] SCA executado em todo PR (bloqueia em CRITICAL/HIGH)
- [ ] SBOM gerado por release e armazenado
- [ ] Processo documentado para aceitar CVEs temporariamente (com prazo e aprovação)
- [ ] Dependências revisadas semanalmente (Dependabot/Renovate)
- [ ] Alert para novas vulnerabilidades em dependências de produção

## Status de Curadoria

- **Segurança:** APPROVED
- **Licença:** REWRITTEN_ORIGINAL (baseado em documentações de ferramentas open source)
- **Publicação:** OK_FOR_PUBLIC_REPO
