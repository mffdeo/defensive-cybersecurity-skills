---
name: backend-security-coder
description: "Guia de desenvolvimento seguro para backends: validação de entrada, prevenção de injeção, gerenciamento de sessões, segurança de APIs e proteção de dados sensíveis"
category: secure-coding
level: intermediário
license: CC-BY-4.0
version: 1.0
audit_status: APPROVED
---

# Backend Security Coder

## Objetivo

Orientar desenvolvedores backend na escrita de código seguro, cobrindo as principais categorias de vulnerabilidades (OWASP Top 10) com exemplos práticos de código seguro vs. inseguro em Python, Node.js e Go.

## Categoria

Secure Coding / AppSec

## Nível

Intermediário

## Quando Usar

- Durante desenvolvimento de novos endpoints ou funcionalidades
- Em revisão de código (code review) focada em segurança
- Ao migrar código legado para práticas mais seguras
- Em treinamentos de desenvolvimento seguro

## Quando NÃO Usar

- Como substituto de SAST automático ou pentest

## Pré-requisitos

- Conhecimento de pelo menos uma linguagem backend (Python, Node, Go, Java)
- Ambiente de desenvolvimento local

## Procedimento Seguro

### Área 1 — Prevenção de SQL Injection

```python
# INSEGURO — nunca faça isso
def get_user_insecure(username: str):
    query = f"SELECT * FROM users WHERE username = '{username}'"
    return db.execute(query)  # SQL injection: username = "' OR 1=1 --"

# SEGURO — parameterized query
def get_user_secure(username: str):
    query = "SELECT id, email, role FROM users WHERE username = %s"
    return db.execute(query, (username,))  # parâmetro separado da query

# ORM também é seguro (SQLAlchemy)
def get_user_orm(username: str):
    return db.query(User).filter(User.username == username).first()
```

### Área 2 — Validação e Sanitização de Entrada

```python
# Usar Pydantic para validação rigorosa
from pydantic import BaseModel, EmailStr, validator
import re

class CreateUserRequest(BaseModel):
    username: str
    email: EmailStr
    age: int

    @validator("username")
    def username_valid(cls, v):
        if not re.match(r"^[a-zA-Z0-9_]{3,30}$", v):
            raise ValueError("Username inválido")
        return v

    @validator("age")
    def age_valid(cls, v):
        if not 0 < v < 150:
            raise ValueError("Idade inválida")
        return v
```

### Área 3 — Prevenção de Path Traversal

```python
import os
from pathlib import Path

UPLOAD_DIR = Path("/app/uploads")

def get_file_secure(filename: str) -> Path:
    # Resolver path e verificar que está dentro do diretório permitido
    safe_path = (UPLOAD_DIR / filename).resolve()
    if not safe_path.is_relative_to(UPLOAD_DIR):
        raise PermissionError("Acesso negado")
    return safe_path

# INSEGURO:
# file_path = f"/app/uploads/{filename}"  # filename = "../../etc/passwd"
```

### Área 4 — Prevenção de Command Injection

```python
import subprocess
import shlex

# INSEGURO
def run_insecure(user_input: str):
    os.system(f"ping {user_input}")  # user_input = "8.8.8.8; rm -rf /"

# SEGURO — usar lista de argumentos, nunca shell=True com input do usuário
def run_secure(host: str):
    if not re.match(r"^[a-zA-Z0-9.-]{1,253}$", host):
        raise ValueError("Host inválido")
    result = subprocess.run(
        ["ping", "-c", "4", host],
        capture_output=True, text=True, timeout=30
    )
    return result.stdout
```

### Área 5 — Headers de Segurança HTTP

```python
# FastAPI/Starlette middleware
from starlette.middleware.base import BaseHTTPMiddleware

class SecurityHeadersMiddleware(BaseHTTPMiddleware):
    async def dispatch(self, request, call_next):
        response = await call_next(request)
        response.headers["X-Content-Type-Options"] = "nosniff"
        response.headers["X-Frame-Options"] = "DENY"
        response.headers["Strict-Transport-Security"] = "max-age=31536000; includeSubDomains"
        response.headers["Content-Security-Policy"] = "default-src 'self'"
        response.headers["Referrer-Policy"] = "strict-origin-when-cross-origin"
        return response
```

### Área 6 — Logging Seguro (sem dados sensíveis)

```python
import logging
import re

logger = logging.getLogger(__name__)

SENSITIVE_PATTERNS = [
    (r'"password"\s*:\s*"[^"]*"', '"password": "[REDACTED]"'),
    (r'"token"\s*:\s*"[^"]*"', '"token": "[REDACTED]"'),
    (r'\b[0-9]{16}\b', '[CARD_REDACTED]'),  # números de cartão
]

def safe_log(message: str) -> str:
    for pattern, replacement in SENSITIVE_PATTERNS:
        message = re.sub(pattern, replacement, message, flags=re.IGNORECASE)
    return message

# Nunca logar: senhas, tokens, dados de cartão, CPF, dados médicos
```

## Checklist de Segurança

- [ ] Queries de banco com parameterized statements (sem concatenação de strings)
- [ ] Validação de entrada em todos os endpoints (tipo, formato, tamanho)
- [ ] Path traversal prevenido com resolução e verificação de caminho
- [ ] Comandos de sistema sem shell=True e sem input direto do usuário
- [ ] Headers de segurança HTTP configurados
- [ ] Logs sem dados sensíveis
- [ ] Mensagens de erro genéricas para o cliente
- [ ] Dependências auditadas regularmente

## Status de Curadoria

- **Segurança:** APPROVED
- **Licença:** REWRITTEN_ORIGINAL (baseado em OWASP Secure Coding Practices)
- **Publicação:** OK_FOR_PUBLIC_REPO

## Observações

Referências: OWASP Top 10 (2021), OWASP Secure Coding Practices Quick Reference Guide, CWE/SANS Top 25.
