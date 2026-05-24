---
name: secrets-management
description: "Guia defensivo para gerenciar secrets, API keys, credenciais e certificados com HashiCorp Vault, AWS Secrets Manager e boas práticas de rotação automática"
category: devsecops
level: intermediário
license: CC-BY-4.0
version: 1.0
audit_status: APPROVED
---

# Secrets Management

## Objetivo

Implementar gerenciamento seguro de secrets (senhas, API keys, certificados, tokens) para eliminar credenciais hardcoded, automatizar rotação e garantir rastreabilidade de acesso a dados sensíveis.

## Categoria

DevSecOps / Secrets Security

## Nível

Intermediário

## Quando Usar

- Ao configurar pipelines de CI/CD
- Ao migrar credenciais hardcoded para um cofre de secrets
- Ao implementar rotação automática de credenciais
- Ao auditar acesso a secrets em aplicações

## Quando NÃO Usar

- Para armazenar dados de usuários (use banco de dados com criptografia)
- Para compartilhar credenciais de produção entre desenvolvedores via secrets manager sem auditoria

## Pré-requisitos

- Acesso ao ambiente de infraestrutura
- Permissão para configurar variáveis de ambiente e cofre de secrets
- Pipeline de CI/CD configurado

## Entrada Esperada

- Inventário de secrets existentes (resultado de varredura com `git-secrets`, `trufflehog`, `gitleaks`)
- Mapa de quais serviços consomem quais secrets
- Ferramenta de secrets management a ser usada

## Saída Esperada

- Secrets removidos do código-fonte e de repositórios Git
- Secrets centralizados no cofre com controle de acesso
- Rotação automática configurada
- Auditoria de acesso habilitada

## Procedimento Seguro

### Passo 1 — Auditoria de Secrets Existentes

```bash
# Varrer histórico Git por secrets expostos (execute no seu próprio repo)
gitleaks detect --source . --report-format json --report-path secrets-report.json

# Verificar arquivos de configuração
trufflehog git file://. --only-verified

# Listar variáveis de ambiente em uso
grep -r "os.environ\|os.getenv\|process.env" --include="*.py" --include="*.js" .
```

> **Ação imediata:** Se secrets reais forem encontrados no histórico Git, rotacione-os IMEDIATAMENTE — não é suficiente apenas remover do código.

### Passo 2 — Configurar HashiCorp Vault (self-hosted)

```bash
# Inicializar e unseal (ambiente de desenvolvimento)
vault operator init -key-shares=5 -key-threshold=3
vault operator unseal  # repetir 3x com chaves diferentes

# Criar policy de acesso mínimo
vault policy write app-policy - <<EOF
path "secret/data/myapp/*" {
  capabilities = ["read"]
}
EOF

# Criar AppRole para a aplicação
vault auth enable approle
vault write auth/approle/role/myapp \
    token_policies="app-policy" \
    token_ttl=1h \
    token_max_ttl=4h
```

### Passo 3 — Integrar com AWS Secrets Manager

```bash
# Criar secret
aws secretsmanager create-secret \
    --name "prod/myapp/database" \
    --secret-string '{"username":"app","password":"<gerado_automaticamente>"}'

# Ler secret na aplicação (nunca logar o valor)
aws secretsmanager get-secret-value \
    --secret-id "prod/myapp/database" \
    --query SecretString \
    --output text

# Configurar rotação automática
aws secretsmanager rotate-secret \
    --secret-id "prod/myapp/database" \
    --rotation-lambda-arn arn:aws:lambda:... \
    --rotation-rules AutomaticallyAfterDays=30
```

### Passo 4 — Variáveis de Ambiente em CI/CD

```yaml
# GitHub Actions — exemplo seguro
jobs:
  deploy:
    env:
      DB_PASSWORD: ${{ secrets.DB_PASSWORD }}  # secret configurado no repo
    steps:
      - run: |
          # NUNCA fazer echo de secrets
          # NUNCA logar variáveis de ambiente completas
          echo "Conectando ao banco..."
```

### Passo 5 — Prevenção de Regressão

```bash
# pre-commit hook para prevenir commit de secrets
pip install pre-commit detect-secrets

# .pre-commit-config.yaml
repos:
  - repo: https://github.com/Yelp/detect-secrets
    rev: v1.4.0
    hooks:
      - id: detect-secrets
        args: ['--baseline', '.secrets.baseline']
```

## Checklist de Segurança

- [ ] Nenhuma credencial hardcoded no código-fonte
- [ ] Histórico Git varrido por secrets expostos
- [ ] Secrets rotacionados se histórico Git foi comprometido
- [ ] Acesso a secrets via policy de menor privilégio
- [ ] Rotação automática configurada (máximo 90 dias)
- [ ] Auditoria de acesso a secrets habilitada
- [ ] Secrets não são logados em nenhuma camada
- [ ] Pre-commit hook para detectar secrets ativos

## Exemplo Seguro e Controlado

> **Ambiente:** Aplicação local com .env para desenvolvimento

```python
# app/config.py — leitura segura de secrets
import os
import boto3
import json

def get_secret(secret_name: str) -> dict:
    client = boto3.client("secretsmanager", region_name="us-east-1")
    response = client.get_secret_value(SecretId=secret_name)
    return json.loads(response["SecretString"])

# Em desenvolvimento: usar .env (nunca commitado)
# Em produção: usar Vault ou AWS Secrets Manager
DB_CONFIG = get_secret("prod/myapp/database") if os.getenv("ENV") == "prod" \
    else {"username": os.getenv("DB_USER"), "password": os.getenv("DB_PASS")}
```

## Limitações

- Vault self-hosted requer operação e backup adequados (alta disponibilidade)
- Rotação automática pode causar downtime se aplicação não suportar múltiplas credenciais válidas simultâneas
- Secrets em memória ainda podem ser expostos em core dumps

## Status de Curadoria

- **Segurança:** APPROVED
- **Licença:** REWRITTEN_ORIGINAL (baseado em OWASP Secrets Management Cheat Sheet)
- **Publicação:** OK_FOR_PUBLIC_REPO

## Observações

Referências: OWASP Secrets Management Cheat Sheet, CIS Benchmark, HashiCorp Vault docs, AWS Secrets Manager docs.
