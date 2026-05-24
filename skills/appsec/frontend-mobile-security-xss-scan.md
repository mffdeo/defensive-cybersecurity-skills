---
name: frontend-mobile-security-xss-scan
description: "Varredura e prevenção de XSS em aplicações frontend e mobile: detecção de pontos de injeção, análise estática e implementação de controles defensivos"
category: appsec
level: intermediário
license: CC-BY-4.0
version: 1.0
audit_status: APPROVED
---

# Frontend & Mobile Security — XSS Scan

## Objetivo

Identificar e corrigir vulnerabilidades de Cross-Site Scripting (XSS) em aplicações frontend e mobile, usando análise estática de código e implementação de controles defensivos como CSP e sanitização.

## Categoria

AppSec / Frontend Security

## Nível

Intermediário

## Quando Usar

- Durante code review de componentes frontend que renderizam dados externos
- Em auditoria de segurança de aplicações web
- Antes de lançar features que exibem conteúdo gerado por usuários

## Quando NÃO Usar

- Para testar vulnerabilidades XSS em sites de terceiros sem autorização

## Procedimento Seguro

### Passo 1 — Identificar Superfícies de Injeção

```bash
# Buscar padrões de risco em código React/TypeScript
grep -rn "dangerouslySetInnerHTML" src/
grep -rn "innerHTML" src/
grep -rn "document.write" src/
grep -rn "eval(" src/
grep -rn "setTimeout.*'" src/ | grep -v "test"

# Buscar uso de v-html em Vue.js
grep -rn "v-html" src/

# Angular — bypassSecurityTrust
grep -rn "bypassSecurityTrust" src/
```

### Passo 2 — Análise com ESLint Security

```bash
# Instalar plugin de segurança ESLint
npm install --save-dev eslint-plugin-security eslint-plugin-no-unsanitized

# .eslintrc.json
{
    "plugins": ["security", "no-unsanitized"],
    "rules": {
        "no-unsanitized/method": "error",
        "no-unsanitized/property": "error",
        "security/detect-object-injection": "warn"
    }
}

npm run lint
```

### Passo 3 — Corrigir XSS em React

```tsx
// INSEGURO — renderizar HTML sem sanitização
const Comment = ({ text }: { text: string }) => (
    <div dangerouslySetInnerHTML={{ __html: text }} />
);

// SEGURO — opção 1: usar texto puro (escaping automático)
const Comment = ({ text }: { text: string }) => (
    <div>{text}</div>
);

// SEGURO — opção 2: se HTML necessário, sanitizar com DOMPurify
import DOMPurify from 'dompurify';
const Comment = ({ html }: { html: string }) => {
    const clean = DOMPurify.sanitize(html, {
        ALLOWED_TAGS: ['b', 'i', 'em', 'strong', 'a'],
        ALLOWED_ATTR: ['href']
    });
    return <div dangerouslySetInnerHTML={{ __html: clean }} />;
};
```

### Passo 4 — Implementar CSP

```nginx
# nginx — Content-Security-Policy header
add_header Content-Security-Policy "
    default-src 'self';
    script-src 'self' 'nonce-$request_id';
    style-src 'self' 'unsafe-inline';
    img-src 'self' data: https:;
    connect-src 'self' https://api.myapp.com;
    frame-ancestors 'none';
" always;
```

### Passo 5 — Mobile — WebView Security (Android)

```kotlin
// Configurar WebView com segurança
webView.settings.apply {
    javaScriptEnabled = false  // desabilitar se não necessário
    allowFileAccess = false
    allowContentAccess = false
    setGeolocationEnabled(false)
}

// Se JS necessário, restringir origem
webView.webViewClient = object : WebViewClient() {
    override fun shouldOverrideUrlLoading(view: WebView?, request: WebResourceRequest?): Boolean {
        val url = request?.url ?: return true
        val allowedHosts = setOf("app.myservice.com", "auth.myservice.com")
        return url.host !in allowedHosts  // bloquear outros hosts
    }
}
```

## Checklist de Segurança XSS

- [ ] Sem dangerouslySetInnerHTML com input não sanitizado
- [ ] DOMPurify instalado e configurado para conteúdo HTML externo
- [ ] CSP implementado e testado (usar evaluator.csplite.com)
- [ ] ESLint security plugin executando em CI/CD
- [ ] WebViews Android/iOS com JS desabilitado se possível
- [ ] URL validation em webViews com lista de hosts permitidos

## Status de Curadoria

- **Segurança:** APPROVED
- **Licença:** REWRITTEN_ORIGINAL (baseado em OWASP XSS Prevention Cheat Sheet)
- **Publicação:** OK_FOR_PUBLIC_REPO
