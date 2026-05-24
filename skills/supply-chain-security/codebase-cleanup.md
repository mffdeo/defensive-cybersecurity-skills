---
name: codebase-cleanup-deps-audit
description: "Limpeza e auditoria de codebase: remoção de código morto, auditoria de dependências não utilizadas, verificação de secrets expostos e housekeeping de segurança"
category: supply-chain-security
level: iniciante
license: CC-BY-4.0
version: 1.0
audit_status: APPROVED
---

# Codebase Cleanup & Deps Audit

## Objetivo

Executar limpeza e auditoria de segurança em uma codebase existente: remover código morto, identificar dependências não utilizadas, verificar exposição de secrets e aplicar boas práticas de higiene de repositório.

## Categoria

Supply Chain Security / DevSecOps

## Nível

Iniciante

## Quando Usar

- Antes de publicar um repositório (público ou privado)
- Em auditorias periódicas de manutenção
- Ao assumir manutenção de codebase legada

## Procedimento Seguro

### Passo 1 — Varredura por Secrets

```bash
# git-secrets (detecta patterns em commits e staged files)
git secrets --install
git secrets --register-aws
git secrets --scan

# gitleaks (varredura completa do histórico)
gitleaks detect --source . --report-format json --report-path gitleaks-report.json

# trufflehog (verifica credenciais verificáveis)
trufflehog git file://. --only-verified

# Se secrets encontrados no histórico Git:
# 1. Rotacionar credencial IMEDIATAMENTE (não esperar limpar o git)
# 2. Limpar do histórico com git-filter-repo (não rebase/amend):
pip install git-filter-repo
git filter-repo --path .env --invert-paths
```

### Passo 2 — Dependências Não Utilizadas

```bash
# Node.js
npx depcheck

# Python
pip install pipreqs pip-check-reqs
pip-extra-reqs . requirements.txt  # importado mas não listado
pip-missing-reqs . requirements.txt  # listado mas não importado

# Go
go mod tidy  # remove deps não utilizadas automaticamente
```

### Passo 3 — Arquivos Sensíveis que Não Deveriam Estar no Repo

```bash
# Verificar arquivos problemáticos no Git
git log --all --full-history -- ".env"
git log --all --full-history -- "*.pem"
git log --all --full-history -- "*.key"

# Listar arquivos grandes (possível binário ou dump)
git rev-list --objects --all | \
    git cat-file --batch-check='%(objecttype) %(objectname) %(objectsize) %(rest)' | \
    awk '/^blob/ {print substr($0,6)}' | \
    sort --numeric-sort --key=2 | \
    tail -20

# Verificar .gitignore está correto
cat .gitignore | grep -E "\.env|node_modules|__pycache__|\.key|\.pem"
```

### Passo 4 — Código Morto

```bash
# JavaScript/TypeScript — encontrar código não usado
npx ts-prune  # funções e variáveis exportadas mas não importadas

# Python
pip install vulture
vulture src/ --min-confidence 80

# PHP
# PHPStan ou Psalm com modo strict
```

### Passo 5 — Verificação do .gitignore

```bash
# Template de .gitignore seguro
cat > .gitignore << 'EOF'
# Secrets e credenciais
.env
.env.*
*.pem
*.key
*.p12
*.pfx
secrets.json
credentials.json

# Dependências
node_modules/
__pycache__/
*.pyc
.venv/
vendor/

# Build
dist/
build/
*.log

# IDE
.vscode/
.idea/
EOF
```

## Checklist de Cleanup

- [ ] Histórico Git varrido por secrets (gitleaks)
- [ ] Nenhum arquivo .env, *.key, *.pem no histórico ou no repo
- [ ] Dependências não utilizadas removidas
- [ ] .gitignore completo e correto
- [ ] Código morto identificado e removido ou documentado
- [ ] README atualizado e licença presente

## Status de Curadoria

- **Segurança:** APPROVED
- **Licença:** REWRITTEN_ORIGINAL (práticas de higiene de repositório de domínio público)
- **Publicação:** OK_FOR_PUBLIC_REPO
