---
name: sast-configuration
description: "Configuração e integração de ferramentas SAST (Semgrep, CodeQL, Bandit, SonarQube) em pipelines CI/CD para análise estática de segurança de código"
category: devsecops
level: intermediário
license: CC-BY-4.0
version: 1.0
audit_status: APPROVED
---

# SAST Configuration

## Objetivo

Configurar ferramentas de análise estática de segurança (SAST) e integrá-las em pipelines CI/CD para detectar vulnerabilidades no código antes de chegar à produção. Cobre Semgrep, CodeQL, Bandit e SonarQube.

## Categoria

DevSecOps / SAST

## Nível

Intermediário

## Quando Usar

- Ao configurar um novo pipeline de CI/CD
- Ao adicionar segurança em pipeline existente
- Ao padronizar análise de segurança em múltiplos repositórios

## Procedimento Seguro

### Semgrep (multi-linguagem, rápido)

```yaml
# .github/workflows/sast.yml
name: SAST
on: [push, pull_request]

jobs:
  semgrep:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: returntocorp/semgrep-action@v1
        with:
          config: >-
            p/security-audit
            p/owasp-top-ten
            p/python
          auditOn: push
          generateSarif: "1"
      - uses: github/codeql-action/upload-sarif@v3
        if: always()
        with:
          sarif_file: semgrep.sarif
```

### CodeQL (GitHub, profundo)

```yaml
# .github/workflows/codeql.yml
name: CodeQL
on:
  push:
    branches: [main]
  pull_request:
    branches: [main]
  schedule:
    - cron: '30 1 * * 0'  # semanal

jobs:
  analyze:
    runs-on: ubuntu-latest
    permissions:
      security-events: write
    strategy:
      matrix:
        language: ['python', 'javascript']
    steps:
      - uses: actions/checkout@v4
      - uses: github/codeql-action/init@v3
        with:
          languages: ${{ matrix.language }}
          queries: security-extended
      - uses: github/codeql-action/autobuild@v3
      - uses: github/codeql-action/analyze@v3
```

### Bandit (Python)

```bash
# Instalação e uso básico
pip install bandit

# Análise completa com relatório
bandit -r src/ -f json -o bandit-report.json -ll

# Integração no pre-commit
# .pre-commit-config.yaml
repos:
  - repo: https://github.com/PyCQA/bandit
    rev: 1.7.5
    hooks:
      - id: bandit
        args: ["-c", "pyproject.toml"]
```

### SonarQube (auto-hosted)

```yaml
# sonar-project.properties
sonar.projectKey=myproject
sonar.sources=src
sonar.exclusions=**/test/**,**/*.spec.*
sonar.python.coverage.reportPaths=coverage.xml

# Quality Gate recomendado:
# - New Code: 0 blocker issues, 0 critical security hotspots
# - Coverage: >= 80% em código novo
```

### Configuração de Baseline e Falsos Positivos

```yaml
# Semgrep — marcar falso positivo
# nosemgrep: rule-id
result = do_something()  # nosemgrep: python.lang.security.audit.dangerous-system-call

# Bandit — excluir linha
os.system("echo hello")  # nosec B605

# CodeQL — criar exclusão no arquivo .codeql
paths-ignore:
  - "tests/"
  - "docs/"
```

## Checklist de Segurança

- [ ] SAST executado em todo PR antes do merge
- [ ] Findings bloqueiam merge se severity >= HIGH
- [ ] Falsos positivos documentados, não apenas suprimidos
- [ ] Regras customizadas para padrões específicos do projeto
- [ ] Relatórios de SAST revisados semanalmente
- [ ] Baseline de dívida técnica de segurança registrado

## Status de Curadoria

- **Segurança:** APPROVED
- **Licença:** REWRITTEN_ORIGINAL (baseado em documentações oficiais das ferramentas — Apache 2.0/LGPL)
- **Publicação:** OK_FOR_PUBLIC_REPO

## Observações

Referências: Semgrep docs, CodeQL docs, OWASP DevSecOps Guideline, NIST SP 800-218 (SSDF).
