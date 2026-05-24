---
name: api-security-best-practices
description: "Guia defensivo para projetar e auditar APIs seguras com autenticação, autorização, validação de entrada e proteção contra vulnerabilidades comuns"
category: api-security
level: intermediário
license: CC-BY-4.0
version: 1.0
audit_status: APPROVED
---

# API Security Best Practices

## Objetivo

Orientar desenvolvedores e revisores de segurança na construção e auditoria de APIs seguras, cobrindo autenticação, autorização, validação de entrada, rate limiting e proteção contra as principais categorias de vulnerabilidades de API (OWASP API Security Top 10).

## Categoria

API Security / AppSec

## Nível

Intermediário

## Quando Usar

- Ao projetar novos endpoints de API (REST, GraphQL, gRPC)
- Ao revisar segurança de APIs existentes
- Antes de expor uma API publicamente ou para parceiros
- Durante auditorias de segurança de aplicações
- Ao preparar aplicações para certificações de segurança

## Quando NÃO Usar

- Para testar APIs de terceiros sem autorização formal escrita
- Como substituto de um pentest profissional contratado

## Pré-requisitos

- Conhecimento básico de HTTP e REST
- Acesso ao código-fonte ou documentação da API
- Ambiente de desenvolvimento ou staging para testes

## Entrada Esperada

- Código-fonte da API ou documentação OpenAPI/Swagger
- Ambiente de desenvolvimento/staging acessível
- Requisitos de negócio e perfis de usuário

## Saída Esperada

- Checklist de segurança verificado
- Lista de vulnerabilidades encontradas com severidade
- Recomendações de remediação priorizadas

## Procedimento Seguro

### Passo 1 — Autenticação e Gerenciamento de Tokens

Verifique e implemente:

```
- Usar OAuth 2.0 / OpenID Connect para APIs de terceiros
- JWT com algoritmo RS256 ou ES256 (nunca HS256 em produção compartilhada)
- Expiração de tokens curta (15min para access tokens)
- Refresh tokens com rotação automática
- API keys com escopo mínimo, armazenadas com hash
```

Checklist de JWT:
- [ ] Algoritmo não é `none`
- [ ] Chave de assinatura não está no payload
- [ ] `exp` e `iat` são validados
- [ ] Audience (`aud`) é validado

### Passo 2 — Autorização (OWASP API1, API5)

```
- Implementar verificação de autorização em CADA endpoint
- Nunca confiar em IDs fornecidos pelo cliente sem verificar propriedade
- Usar RBAC ou ABAC consistente
- Verificar autorização a nível de objeto (prevenir IDOR)
- Verificar autorização a nível de função (prevenir privilege escalation)
```

Exemplo de verificação correta (pseudocódigo):
```python
def get_document(request, document_id):
    doc = Document.get(document_id)
    if doc.owner_id != request.user.id:
        raise PermissionDenied("Acesso não autorizado")
    return doc
```

### Passo 3 — Validação de Entrada

```
- Validar tipo, formato, tamanho e intervalo de TODOS os parâmetros
- Usar schemas de validação (Pydantic, Joi, Zod, JSON Schema)
- Rejeitar campos não esperados (allowlist, não blocklist)
- Sanitizar antes de passar para queries de banco de dados
- Limitar tamanho de payload (ex: 1MB para JSON)
```

### Passo 4 — Rate Limiting e Proteção contra Abuso

```
- Implementar rate limiting por IP e por usuário autenticado
- Limitar tentativas de login/reset de senha
- Usar CAPTCHA ou proof-of-work para endpoints sensíveis
- Retornar 429 Too Many Requests com Retry-After header
- Monitorar e alertar sobre padrões anômalos
```

### Passo 5 — Headers de Segurança e CORS

```
- CORS: permitir apenas origens confiáveis
- HSTS: Strict-Transport-Security: max-age=31536000; includeSubDomains
- Content-Type: não processar se diferente do esperado
- Não expor stack traces ou detalhes internos em respostas de erro
- Versionar APIs (/v1/, /v2/) para deprecação controlada
```

### Passo 6 — Logging e Monitoramento

```
- Logar: autenticações (sucesso e falha), acessos a dados sensíveis, erros 4xx/5xx
- Não logar: senhas, tokens, dados de cartão, dados pessoais sensíveis
- Alertas automáticos para: múltiplos 401/403, picos de requisições, acesso a endpoints admin
```

## Checklist de Segurança

- [ ] Autenticação obrigatória em todos os endpoints (exceto os explicitamente públicos)
- [ ] Autorização verificada a nível de objeto E de função
- [ ] Validação de entrada em todos os parâmetros de entrada
- [ ] Rate limiting implementado
- [ ] HTTPS obrigatório (sem fallback para HTTP)
- [ ] Tokens JWT validados corretamente (alg, exp, aud)
- [ ] CORS configurado com allowlist de origens
- [ ] Mensagens de erro não expõem detalhes internos
- [ ] Logging de auditoria implementado
- [ ] API keys com escopo mínimo

## Exemplo Seguro e Controlado

> **Ambiente:** Aplicação local em desenvolvimento

```python
# FastAPI — exemplo de endpoint seguro
from fastapi import APIRouter, Depends, HTTPException, status
from app.auth import get_current_user
from app.models import Document

router = APIRouter()

@router.get("/documents/{doc_id}")
def read_document(doc_id: int, current_user = Depends(get_current_user)):
    doc = Document.get_or_404(doc_id)
    if doc.owner_id != current_user.id:
        raise HTTPException(status_code=status.HTTP_403_FORBIDDEN)
    return doc
```

## Limitações

- Esta skill cobre design e revisão; testes de penetração requerem skill específica
- Contextos específicos (GraphQL, gRPC, WebSocket) têm considerações adicionais
- Integração com serviços externos requer revisão adicional de confiança

## Status de Curadoria

- **Segurança:** APPROVED
- **Licença:** REWRITTEN_ORIGINAL (conteúdo autoral baseado em OWASP API Security Top 10)
- **Publicação:** OK_FOR_PUBLIC_REPO

## Observações

Referências: OWASP API Security Top 10 (2023), NIST SP 800-204, RFC 6749 (OAuth 2.0).
