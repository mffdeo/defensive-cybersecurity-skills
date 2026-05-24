---
name: auth-security
description: "Guia defensivo para implementar autenticação e autorização seguras com JWT, OAuth2, MFA e controles de acesso"
category: iam
level: intermediário
license: CC-BY-4.0
version: 1.0
audit_status: APPROVED
---

# Auth Security — Autenticação e Autorização Seguras

## Objetivo

Orientar o design e revisão de sistemas de autenticação e autorização seguros, cobrindo JWT, OAuth 2.0, MFA, gerenciamento de sessões e controles de acesso baseados em princípios de menor privilégio.

## Categoria

IAM / Identity & Access Management

## Nível

Intermediário

## Quando Usar

- Ao implementar sistemas de login e gerenciamento de sessões
- Ao revisar mecanismos de autenticação existentes
- Ao integrar com provedores de identidade externos (SSO, OAuth)
- Ao preparar aplicações para auditoria de segurança

## Quando NÃO Usar

- Para contornar autenticação em sistemas de terceiros
- Como guia de exploração de vulnerabilidades de autenticação

## Pré-requisitos

- Conhecimento básico de HTTP, cookies e tokens
- Acesso ao código-fonte da aplicação
- Ambiente de desenvolvimento para testes

## Entrada Esperada

- Código da aplicação com sistema de autenticação
- Requisitos de usuários e perfis de acesso
- Restrições de negócio (tempo de sessão, MFA obrigatório, etc.)

## Saída Esperada

- Implementação de autenticação segura
- Checklist de controles verificados
- Configuração de MFA e políticas de senha

## Procedimento Seguro

### Passo 1 — Gerenciamento de Credenciais

```
Senhas:
- Hash com bcrypt, Argon2id ou scrypt (NUNCA MD5, SHA1 simples)
- Fator de custo adequado (bcrypt rounds >= 12)
- Salt único por senha (gerado automaticamente pelas libs modernas)
- Política: mínimo 12 caracteres, sem restrição de caracteres especiais
- Verificar vazamentos com HaveIBeenPwned API (k-anonymity)

Exemplo (Python/Passlib):
  from passlib.context import CryptContext
  pwd_context = CryptContext(schemes=["argon2"], deprecated="auto")
  hashed = pwd_context.hash("senha_do_usuario")
```

### Passo 2 — Tokens JWT Seguros

```
- Algoritmo: RS256 ou ES256 (chave pública/privada)
- Claims obrigatórios: iss, sub, aud, exp, iat, jti (ID único)
- Access token: expiração curta (15 minutos)
- Refresh token: expiração longa, armazenado com hash, rotação obrigatória
- Invalidação: blacklist de jti ou rotação de chave para logout global
- Não armazenar dados sensíveis no payload (apenas IDs e roles)
```

### Passo 3 — OAuth 2.0 e OpenID Connect

```
- Usar PKCE (Proof Key for Code Exchange) para todos os fluxos
- Validar state parameter para prevenir CSRF
- Validar redirect_uri contra allowlist estrita
- Inspecionar e validar os claims do ID token
- Não usar implicit flow (deprecated)
- Verificar assinatura do JWT do provedor de identidade
```

### Passo 4 — Autenticação Multifator (MFA)

```
- Suportar TOTP (Google Authenticator, Authy) conforme RFC 6238
- Suportar WebAuthn/FIDO2 como alternativa mais segura
- Códigos de backup: gerar 8-10, armazenar com hash
- Não enviar MFA via SMS como único fator (SIM swapping risk)
- MFA obrigatório para: contas admin, acesso a dados sensíveis
```

### Passo 5 — Gerenciamento de Sessões

```
- Session ID: mínimo 128 bits de entropia, gerado de forma aleatória
- Regenerar session ID após autenticação bem-sucedida
- Cookies: HttpOnly, Secure, SameSite=Strict ou Lax
- Timeout: inatividade (30min) e absoluto (8h para apps corporativas)
- Invalidar sessão imediatamente no logout
- Permitir usuário ver e revogar sessões ativas
```

### Passo 6 — Proteção contra Ataques Comuns

```
Brute force:
- Rate limiting por IP e por usuário
- Lockout temporário após N tentativas falhas (com unlock por email)
- CAPTCHA após falhas repetidas

Credential stuffing:
- Monitorar e alertar para logins de IPs/ASNs incomuns
- Verificar credenciais contra bases de vazamentos

Timing attacks:
- Usar comparação de strings em tempo constante para senhas/tokens
```

## Checklist de Segurança

- [ ] Senhas hasheadas com algoritmo adequado (argon2, bcrypt)
- [ ] Tokens JWT com expiração curta e algoritmo assimétrico
- [ ] MFA disponível (TOTP ou WebAuthn)
- [ ] Session cookies com flags HttpOnly, Secure, SameSite
- [ ] Sessão regenerada após login
- [ ] Rate limiting em endpoints de autenticação
- [ ] Logout invalida sessão no servidor
- [ ] PKCE implementado em fluxos OAuth
- [ ] Logs de autenticação (sucesso e falha) habilitados

## Exemplo Seguro e Controlado

> **Ambiente:** Aplicação local de teste

```python
# Verificação de senha em tempo constante
import secrets
from passlib.context import CryptContext

pwd_context = CryptContext(schemes=["argon2"], deprecated="auto")

def verify_password(plain: str, hashed: str) -> bool:
    return pwd_context.verify(plain, hashed)

# Geração de token seguro
def generate_reset_token() -> str:
    return secrets.token_urlsafe(32)  # 256 bits de entropia
```

## Limitações

- Autenticação federada (SAML, enterprise SSO) requer configuração específica do provedor
- Autenticação mobile tem considerações adicionais (biometria, certificate pinning)

## Status de Curadoria

- **Segurança:** APPROVED
- **Licença:** REWRITTEN_ORIGINAL (baseado em OWASP ASVS, NIST SP 800-63B)
- **Publicação:** OK_FOR_PUBLIC_REPO

## Observações

Referências: OWASP ASVS v4.0 (Capítulo V2), NIST SP 800-63B, RFC 7519 (JWT), RFC 6238 (TOTP).
