---
name: supply-chain-security
description: "Guia defensivo de segurança da cadeia de suprimentos de software: SCA, SBOM, verificação de integridade de dependências e proteção de pipelines CI/CD"
category: supply-chain-security
level: intermediário
license: CC-BY-4.0
version: 1.0
audit_status: APPROVED
---

# Supply Chain Security

## Objetivo

Proteger a cadeia de suprimentos de software contra dependências maliciosas, comprometimento de pacotes, typosquatting e ataques à pipeline de CI/CD. Cobre SCA, SBOM, Sigstore e segurança de repositórios de artefatos.

## Categoria

Supply Chain Security / DevSecOps

## Nível

Intermediário

## Quando Usar

- Ao configurar projetos com dependências externas
- Ao revisar postura de segurança de pipeline CI/CD
- Ao preparar SBOM para compliance (EO 14028, NTIA)
- Ao responder a incidentes envolvendo dependências comprometidas

## Quando NÃO Usar

- Como substituto de revisão manual de código de dependências críticas

## Procedimento Seguro

### Passo 1 — Auditoria de Dependências

```bash
# Node.js
npm audit --audit-level=high
npx better-npm-audit audit

# Python
pip-audit --requirement requirements.txt --output json -f json

# Go
govulncheck ./...

# Multi-linguagem (OSS)
grype dir:.
```

### Passo 2 — Gerar SBOM (Software Bill of Materials)

```bash
# CycloneDX (formato padrão NTIA)
pip install cyclonedx-bom
cyclonedx-bom -i requirements.txt -o sbom.json --format json

# Syft para containers
syft image myapp:latest -o cyclonedx-json=sbom.json

# SPDX (formato alternativo)
syft image myapp:latest -o spdx-json=sbom-spdx.json
```

### Passo 3 — Verificação de Integridade com Sigstore

```bash
# Verificar assinatura de artefato com cosign
cosign verify \
    --certificate-identity "builds@myorg.com" \
    --certificate-oidc-issuer "https://accounts.google.com" \
    myregistry/myapp:v1.2.3

# Assinar artefato no CI/CD (GitHub Actions)
# GITHUB_TOKEN é usado como OIDC identity
cosign sign --yes myregistry/myapp:${{ github.sha }}
```

### Passo 4 — Prevenção de Dependency Confusion

```bash
# npm — usar escopo privado e registry privado
npm config set @myorg:registry https://npm.myorg.com
npm config set //npm.myorg.com/:_authToken ${NPM_TOKEN}

# Bloquear versões exatas (não ranges) em lockfiles
# package-lock.json, poetry.lock, go.sum — SEMPRE commitar no Git
```

### Passo 5 — Segurança de Pipeline CI/CD

```yaml
# GitHub Actions — boas práticas
name: Build
on: [push]
permissions:
  contents: read        # princípio de menor privilégio
  packages: write       # apenas o necessário

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      # Fixar versões de actions com hash (não tag)
      - uses: actions/checkout@b4ffde65f46336ab88eb53be808477a3936bae11
      
      # Verificar checksums de ferramentas externas
      - name: Install tool
        run: |
          curl -L https://tool.example.com/v1.0/tool.tar.gz -o tool.tar.gz
          echo "expected-sha256-hash  tool.tar.gz" | sha256sum -c
          tar xzf tool.tar.gz
```

### Passo 6 — Monitoramento Contínuo

```yaml
# Dependabot (.github/dependabot.yml)
version: 2
updates:
  - package-ecosystem: "npm"
    directory: "/"
    schedule:
      interval: "weekly"
    open-pull-requests-limit: 10
    labels:
      - "security"
      - "dependencies"
```

## Checklist de Segurança

- [ ] Auditoria de dependências executada no CI/CD
- [ ] Lockfiles commitados e não ignorados pelo .gitignore
- [ ] SBOM gerado para cada release
- [ ] Dependabot ou Renovate configurado para atualizações automáticas
- [ ] Permissões de CI/CD com princípio de menor privilégio
- [ ] Actions de terceiros fixadas por hash
- [ ] Assinatura de artefatos com Sigstore/cosign configurada
- [ ] Registry privado configurado para pacotes internos

## Status de Curadoria

- **Segurança:** APPROVED
- **Licença:** REWRITTEN_ORIGINAL (baseado em SLSA, NIST SP 800-218, Sigstore)
- **Publicação:** OK_FOR_PUBLIC_REPO

## Observações

Referências: SLSA Framework, NIST SP 800-218 (SSDF), Executive Order 14028, NTIA SBOM Minimum Elements, Sigstore docs.
