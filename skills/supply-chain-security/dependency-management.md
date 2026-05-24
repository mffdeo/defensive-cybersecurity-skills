---
name: dependency-management-deps-audit
description: "Gerenciamento seguro de dependências de software: auditoria de vulnerabilidades, políticas de versão, automação de updates e prevenção de dependency confusion"
category: supply-chain-security
level: intermediário
license: CC-BY-4.0
version: 1.0
audit_status: APPROVED
---

# Dependency Management & Audit

## Objetivo

Implementar gerenciamento seguro de dependências para detectar vulnerabilidades, manter versões atualizadas e prevenir ataques de supply chain como dependency confusion e typosquatting.

## Categoria

Supply Chain Security / DevSecOps

## Nível

Intermediário

## Quando Usar

- Ao configurar novos projetos com dependências externas
- Ao executar revisão periódica de segurança de dependências
- Ao responder a CVEs em dependências do projeto

## Procedimento Seguro

### Passo 1 — Auditoria Inicial

```bash
# Node.js
npm audit --audit-level=moderate
npm audit fix  # aplica fixes compatíveis
npm audit fix --force  # atualiza versões major (testar cuidadosamente)

# Python
pip install pip-audit
pip-audit --requirement requirements.txt

# Go
go install golang.org/x/vuln/cmd/govulncheck@latest
govulncheck ./...

# Java/Maven
mvn dependency:tree
mvn org.owasp:dependency-check-maven:check
```

### Passo 2 — Lockfiles e Versionamento

```bash
# SEMPRE commitar lockfiles no Git
# package-lock.json, yarn.lock, poetry.lock, go.sum

# .gitignore NÃO deve conter:
# package-lock.json  ← ERRADO
# poetry.lock        ← ERRADO

# Preferir versões exatas em requirements.txt
# RUIM: requests>=2.0
# BOM:  requests==2.31.0

# Python: usar poetry ou pip-tools para lockfile
pip install pip-tools
pip-compile requirements.in  # gera requirements.txt com hashes
```

### Passo 3 — Automação com Dependabot

```yaml
# .github/dependabot.yml
version: 2
updates:
  - package-ecosystem: "npm"
    directory: "/"
    schedule:
      interval: "weekly"
    open-pull-requests-limit: 10
    groups:
      production-dependencies:
        dependency-type: "production"
    ignore:
      - dependency-name: "eslint"
        update-types: ["version-update:semver-major"]

  - package-ecosystem: "pip"
    directory: "/"
    schedule:
      interval: "daily"  # mais frequente para pacotes Python ativos
```

### Passo 4 — Prevenção de Dependency Confusion

```bash
# npm — configurar registry privado para pacotes internos
echo "@myorg:registry=https://registry.npmjs.myorg.com" >> .npmrc

# Publicar pacotes internos no registry público (npm) com nome reservado
# para prevenir que atacante publique versão maliciosa

# Python — verificar que pypi.org não tem pacote com nome similar
pip install safety
safety check --full-report
```

### Passo 5 — Verificar Saúde das Dependências

```bash
# Identificar dependências abandonadas
# Node
npx depcheck  # dependências não utilizadas
npx bundlephobia-cli <package>  # tamanho e impacto

# Verificar manutenção ativa: última release, issues abertas, commits recentes
# Preferir dependências com:
# - Licença compatível (MIT, Apache 2.0, BSD)
# - Releases recentes (< 12 meses)
# - Maintainers ativos
# - Poucos CVEs históricos
```

## Checklist de Segurança

- [ ] Auditoria de dependências no CI/CD (falha em HIGH/CRITICAL)
- [ ] Lockfiles commitados para todos os projetos
- [ ] Dependabot ou Renovate configurado
- [ ] Licenças de dependências revisadas e aprovadas
- [ ] Sem dependências abandonadas em componentes críticos
- [ ] Registry privado para pacotes internos

## Status de Curadoria

- **Segurança:** APPROVED
- **Licença:** REWRITTEN_ORIGINAL (baseado em NIST SP 800-218, OWASP)
- **Publicação:** OK_FOR_PUBLIC_REPO
