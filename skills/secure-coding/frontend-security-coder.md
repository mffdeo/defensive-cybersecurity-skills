---
name: frontend-security-coder
description: "Desenvolvimento seguro de frontend: CSP, prevenção de XSS, CSRF tokens, subresource integrity, segurança de localStorage e boas práticas React/TypeScript"
category: secure-coding
level: intermediário
license: CC-BY-4.0
version: 1.0
audit_status: APPROVED
---

# Frontend Security Coder

## Objetivo

Implementar controles de segurança em aplicações frontend, cobrindo Content Security Policy, prevenção de XSS, proteção CSRF, segurança de armazenamento local e boas práticas de React/TypeScript.

## Categoria

Secure Coding / AppSec

## Nível

Intermediário

## Procedimento Seguro

### Área 1 — Content Security Policy (CSP)

```html
<!-- Meta tag (desenvolvimento) -->
<meta http-equiv="Content-Security-Policy" 
      content="default-src 'self'; script-src 'self'; style-src 'self' 'unsafe-inline'; img-src 'self' data: https:; connect-src 'self' https://api.myapp.com">

<!-- Header HTTP (produção — mais seguro que meta tag) -->
Content-Security-Policy: 
    default-src 'self';
    script-src 'self' 'nonce-{RANDOM_NONCE}';
    style-src 'self' 'nonce-{RANDOM_NONCE}';
    img-src 'self' https: data:;
    connect-src 'self' https://api.myapp.com;
    frame-ancestors 'none';
    form-action 'self';
    upgrade-insecure-requests;
```

### Área 2 — Prevenção de XSS em React

```tsx
// INSEGURO — dangerouslySetInnerHTML com conteúdo do usuário
const UserProfile = ({ bio }: { bio: string }) => (
    <div dangerouslySetInnerHTML={{ __html: bio }} />  // XSS se bio contiver script!
);

// SEGURO — usar texto, não HTML
const UserProfile = ({ bio }: { bio: string }) => (
    <div>{bio}</div>  // React escapa automaticamente
);

// SEGURO — se HTML é necessário, sanitizar com DOMPurify
import DOMPurify from 'dompurify';
const SafeHtml = ({ html }: { html: string }) => (
    <div dangerouslySetInnerHTML={{ 
        __html: DOMPurify.sanitize(html, { USE_PROFILES: { html: true } }) 
    }} />
);
```

### Área 3 — Segurança de Armazenamento

```typescript
// localStorage/sessionStorage — NÃO usar para tokens de autenticação
// Vulnerável a XSS — qualquer script na página pode ler

// SEGURO — tokens em cookies HttpOnly (configurado no servidor)
// O servidor define: Set-Cookie: session=xxx; HttpOnly; Secure; SameSite=Strict

// Se precisar de dados no frontend, use apenas dados não sensíveis
localStorage.setItem('userPreferences', JSON.stringify({
    theme: 'dark',
    language: 'pt-BR'
    // NUNCA: token, senha, dados pessoais sensíveis
}));
```

### Área 4 — Subresource Integrity (SRI)

```html
<!-- CDN scripts com hash de integridade -->
<script 
    src="https://cdn.example.com/lib.min.js"
    integrity="sha384-hash-do-arquivo-aqui"
    crossorigin="anonymous">
</script>

<!-- Gerar hash -->
<!-- openssl dgst -sha384 -binary lib.min.js | openssl base64 -A -->
```

### Área 5 — Formulários e CSRF

```typescript
// CSRF token em SPA (React)
// O token é lido de cookie não-HttpOnly e enviado como header
const csrfToken = document.cookie
    .split('; ')
    .find(row => row.startsWith('csrf-token='))
    ?.split('=')[1];

// Incluir em todas as requisições mutantes (POST, PUT, DELETE)
fetch('/api/update', {
    method: 'POST',
    headers: {
        'Content-Type': 'application/json',
        'X-CSRF-Token': csrfToken ?? ''
    },
    body: JSON.stringify(data)
});
```

### Área 6 — Outros Headers de Segurança

```javascript
// next.js — next.config.js
const securityHeaders = [
    { key: 'X-DNS-Prefetch-Control', value: 'on' },
    { key: 'Strict-Transport-Security', value: 'max-age=63072000; includeSubDomains; preload' },
    { key: 'X-Frame-Options', value: 'SAMEORIGIN' },
    { key: 'X-Content-Type-Options', value: 'nosniff' },
    { key: 'Referrer-Policy', value: 'strict-origin-when-cross-origin' },
    { key: 'Permissions-Policy', value: 'camera=(), microphone=(), geolocation=()' }
];
```

## Checklist de Segurança

- [ ] CSP configurado (header HTTP, não apenas meta tag)
- [ ] Sem dangerouslySetInnerHTML com input do usuário não sanitizado
- [ ] Tokens de autenticação em cookies HttpOnly, não localStorage
- [ ] SRI para scripts e estilos de CDN
- [ ] CSRF protection para formulários
- [ ] Headers de segurança HTTP configurados
- [ ] Dependências npm auditadas (npm audit)

## Status de Curadoria

- **Segurança:** APPROVED
- **Licença:** REWRITTEN_ORIGINAL (baseado em OWASP Front-End Security Cheat Sheet)
- **Publicação:** OK_FOR_PUBLIC_REPO
