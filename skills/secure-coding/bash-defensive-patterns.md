---
name: bash-defensive-patterns
description: "Padrões defensivos para scripts Bash seguros: prevenção de injeção de comando, validação de entrada, tratamento de erros e boas práticas de segurança em shell scripting"
category: secure-coding
level: intermediário
license: CC-BY-4.0
version: 1.0
audit_status: APPROVED
---

# Bash Defensive Patterns

## Objetivo

Escrever scripts Bash seguros que previnam injeção de comando, tratem erros adequadamente, validem entradas e sigam o princípio de menor privilégio. Cobre padrões defensivos para uso em ambientes de produção.

## Categoria

Secure Coding / DevSecOps

## Nível

Intermediário

## Procedimento Seguro

### Padrão 1 — Cabeçalho Seguro Obrigatório

```bash
#!/bin/bash
set -euo pipefail  # -e: sair em erro, -u: variáveis não definidas, -o pipefail
IFS=$'\n\t'        # Internal Field Separator seguro (sem espaços)
```

### Padrão 2 — Validação de Entrada

```bash
# Validar argumentos obrigatórios
if [[ $# -lt 2 ]]; then
    echo "Uso: $0 <hostname> <porta>" >&2
    exit 1
fi

# Validar formato — allowlist (não blocklist)
HOSTNAME="$1"
PORT="$2"

if ! [[ "$HOSTNAME" =~ ^[a-zA-Z0-9._-]{1,253}$ ]]; then
    echo "Hostname inválido: $HOSTNAME" >&2
    exit 1
fi

if ! [[ "$PORT" =~ ^[0-9]{1,5}$ ]] || (( PORT < 1 || PORT > 65535 )); then
    echo "Porta inválida: $PORT" >&2
    exit 1
fi
```

### Padrão 3 — Prevenção de Injeção em Comandos

```bash
# INSEGURO — expansão não protegida
FILE="$1"
cat $FILE        # se FILE="file; rm -rf /"

# SEGURO — quoting obrigatório e validação prévia
# Sempre usar aspas duplas em variáveis
cat "$FILE"

# SEGURO — passar variáveis como argumentos, não concatenar
ssh -o "StrictHostKeyChecking=yes" "$USER@$HOSTNAME" -- ls "$REMOTE_PATH"

# SEGURO — usar arrays para comandos com partes dinâmicas
ARGS=("--timeout" "30" "--output" "$OUTFILE")
curl "${ARGS[@]}" "$URL"
```

### Padrão 4 — Arquivos Temporários Seguros

```bash
# INSEGURO — nome previsível = symlink attack
TMPFILE=/tmp/script-temp.txt

# SEGURO — mktemp cria arquivo com nome único
TMPFILE=$(mktemp /tmp/script-XXXXXX.txt)
trap 'rm -f "$TMPFILE"' EXIT  # limpar ao sair (mesmo com erro)

echo "dados sensíveis" > "$TMPFILE"
# trabalhar com $TMPFILE
# TMPFILE removido automaticamente ao sair
```

### Padrão 5 — Permissões Mínimas

```bash
# Verificar se rodando como root quando necessário
if [[ $EUID -ne 0 ]]; then
    echo "Este script requer root" >&2
    exit 1
fi

# Ou explicitamente rejeitar root
if [[ $EUID -eq 0 ]]; then
    echo "Não execute como root" >&2
    exit 1
fi

# Criar arquivos com permissões restritas
umask 0077  # arquivos criados com 600, diretórios com 700
```

### Padrão 6 — Logging Seguro

```bash
LOG_FILE="/var/log/myscript.log"

log() {
    local level="$1"
    shift
    echo "[$(date -u '+%Y-%m-%dT%H:%M:%SZ')] [$level] $*" >> "$LOG_FILE"
}

# Nunca logar senhas ou tokens
log "INFO" "Iniciando processamento para usuário: $USERNAME"
# log "INFO" "Senha: $PASSWORD"  # NUNCA
```

## Checklist de Segurança

- [ ] `set -euo pipefail` no início do script
- [ ] Todas as variáveis entre aspas duplas
- [ ] Entrada validada com regex de allowlist
- [ ] Sem concatenação de strings em comandos com entrada externa
- [ ] Arquivos temporários com mktemp + trap para limpeza
- [ ] Permissões explicitadas com umask
- [ ] Sem hardcode de senhas ou tokens

## Status de Curadoria

- **Segurança:** APPROVED
- **Licença:** REWRITTEN_ORIGINAL (baseado em Bash scripting best practices — domínio público)
- **Publicação:** OK_FOR_PUBLIC_REPO
