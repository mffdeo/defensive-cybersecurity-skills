---
name: advanced-security
description: "Implementação de controles avançados de segurança em aplicações web: rate limiting, input validation avançada, criptografia de dados, segurança de headers e proteção contra ataques complexos"
category: appsec
level: avançado
license: CC-BY-4.0
version: 1.0
audit_status: APPROVED_WITH_NOTES
---

# Advanced Security Controls

## Objetivo

Implementar controles avançados de segurança em aplicações web cobrindo: rate limiting sofisticado, validação de entrada com schemas, criptografia de dados em camada de aplicação, headers de segurança avançados e proteção contra ataques de segundo ordem.

## Categoria

AppSec / Advanced Security

## Nível

Avançado

## Quando Usar

- Ao fortalecer aplicações que já implementam controles básicos
- Em aplicações com alta exposição pública ou dados sensíveis
- Ao preparar aplicações para auditorias de nível avançado
- Na fase de design ou revisão de arquitetura de segurança

## Procedimento Seguro

### Controle 1 — Rate Limiting Sofisticado

```javascript
// Express.js com Redis — rate limiting por usuário + IP + endpoint
const rateLimit = require('express-rate-limit');
const RedisStore = require('rate-limit-redis');
const redis = require('redis');

const client = redis.createClient({ url: process.env.REDIS_URL });

// Rate limit por endpoint com janela deslizante
const loginLimiter = rateLimit({
    windowMs: 15 * 60 * 1000,  // 15 minutos
    max: 10,  // máx 10 tentativas
    keyGenerator: (req) => {
        // Combinar IP + username para prevenir distributed brute force
        return `${req.ip}:${req.body.username || 'unknown'}`;
    },
    store: new RedisStore({ sendCommand: (...args) => client.sendCommand(args) }),
    handler: (req, res) => {
        res.status(429).json({
            error: 'Too many requests',
            retry_after: Math.ceil(req.rateLimit.resetTime / 1000)
        });
    },
    standardHeaders: true,
    legacyHeaders: false
});

app.post('/auth/login', loginLimiter, loginHandler);
```

### Controle 2 — Criptografia em Camada de Aplicação

```python
# Criptografar dados sensíveis antes de salvar no banco
from cryptography.fernet import Fernet
import os
import base64

class FieldEncryption:
    def __init__(self):
        # Chave de criptografia de variável de ambiente (ou KMS)
        key = os.environ['FIELD_ENCRYPTION_KEY'].encode()
        self.cipher = Fernet(base64.urlsafe_b64encode(key[:32]))
    
    def encrypt(self, data: str) -> str:
        return self.cipher.encrypt(data.encode()).decode()
    
    def decrypt(self, encrypted: str) -> str:
        return self.cipher.decrypt(encrypted.encode()).decode()

# Uso: criptografar CPF, dados de saúde, etc. antes de salvar
encryption = FieldEncryption()
encrypted_cpf = encryption.encrypt("123.456.789-00")
# Salvar encrypted_cpf no banco — nunca o CPF em plaintext
```

### Controle 3 — Validação com JSON Schema

```python
from jsonschema import validate, ValidationError, draft7_format_checker

CREATE_USER_SCHEMA = {
    "type": "object",
    "properties": {
        "email": {"type": "string", "format": "email", "maxLength": 254},
        "name": {"type": "string", "minLength": 2, "maxLength": 100, "pattern": "^[\\w\\s'-]+$"},
        "age": {"type": "integer", "minimum": 0, "maximum": 150}
    },
    "required": ["email", "name"],
    "additionalProperties": False  # rejeitar campos desconhecidos
}

def validate_request(data: dict, schema: dict) -> dict:
    try:
        validate(instance=data, schema=schema, format_checker=draft7_format_checker)
        return data
    except ValidationError as e:
        raise ValueError(f"Validação falhou: {e.message}")
```

### Controle 4 — Proteção contra Ataques de Segundo Ordem

```python
# Ataques de segundo ordem: dados armazenados são usados em contexto inseguro
# Ex: nome de usuário armazenado é depois usado em shell command

# Estratégia: sanitizar no OUTPUT, não apenas no INPUT
# E usar escaping apropriado para cada contexto

def render_to_html(user_name: str) -> str:
    """Escapar para contexto HTML."""
    import html
    return f"<p>Olá, {html.escape(user_name)}!</p>"

def use_in_sql(user_name: str, db) -> list:
    """Parameterized query — não interpolar user_name."""
    return db.execute("SELECT * FROM users WHERE name = %s", (user_name,))

def use_in_shell(user_name: str) -> None:
    """Nunca usar diretamente em shell — usar subprocess com lista."""
    import subprocess
    if not user_name.isalnum():
        raise ValueError("Nome inválido para esta operação")
    subprocess.run(["process_user", user_name], capture_output=True)
```

### Controle 5 — Logging de Segurança Estruturado

```python
import structlog
import uuid
from datetime import datetime, timezone

log = structlog.get_logger()

def log_security_event(
    event_type: str,
    user_id: str,
    request_id: str,
    outcome: str,
    **kwargs
) -> None:
    """Log de evento de segurança — estruturado e sem dados sensíveis."""
    log.info(
        "security_event",
        event_id=str(uuid.uuid4()),
        timestamp=datetime.now(timezone.utc).isoformat(),
        event_type=event_type,
        user_id=user_id,
        request_id=request_id,
        outcome=outcome,  # "success" ou "failure"
        **{k: v for k, v in kwargs.items() 
           if k not in ("password", "token", "secret", "card_number")}
    )
```

## Checklist de Controles Avançados

- [ ] Rate limiting por usuário + IP (não apenas IP)
- [ ] Dados sensíveis criptografados em camada de aplicação
- [ ] Validação de input com schema (additionalProperties: false)
- [ ] Output encoding por contexto (HTML, SQL, shell)
- [ ] Logging estruturado de eventos de segurança
- [ ] Sem dados sensíveis em logs

## Status de Curadoria

- **Segurança:** APPROVED_WITH_NOTES (expandir para formato padrão de skill — feito nesta versão)
- **Licença:** REWRITTEN_ORIGINAL (baseado em OWASP ASVS avançado)
- **Publicação:** OK_FOR_PUBLIC_REPO
