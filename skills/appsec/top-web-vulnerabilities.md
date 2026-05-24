---
name: top-web-vulnerabilities
description: "Guia educativo das principais vulnerabilidades web (OWASP Top 10): o que são, como detectar no próprio código e como corrigir — foco defensivo"
category: appsec
level: iniciante
license: CC-BY-4.0
version: 1.0
audit_status: APPROVED_WITH_NOTES
---

# Top Web Vulnerabilities — OWASP Top 10 (2021)

## Objetivo

Educar desenvolvedores e equipes de segurança sobre as 10 categorias de vulnerabilidade web mais críticas (OWASP Top 10 2021), com foco em como identificar no próprio código e corrigir. Exemplos são ilustrativos em ambiente de desenvolvimento local.

## Categoria

AppSec / Educacional

## Nível

Iniciante

## Quando Usar

- Em treinamentos de desenvolvimento seguro
- Em revisão de código focada em segurança
- Para onboarding de novos desenvolvedores em práticas de AppSec

> **Aviso:** Os exemplos de código "inseguro" são mostrados apenas para fins educativos. Nunca teste vulnerabilidades em aplicações que não são suas ou sem autorização formal.

## A01 — Broken Access Control

```
O que é: Usuário acessa recursos/operações além do permitido.

Detectar no código:
- Endpoints sem verificação de autorização
- IDs de objetos fornecidos pelo cliente sem verificação de propriedade
- Funções admin acessíveis sem verificar role

Corrigir:
✓ Verificar autorização em CADA requisição (nunca apenas no frontend)
✓ Usar RBAC/ABAC centralizado
✓ Verificar que o objeto pertence ao usuário autenticado
✓ Denegar por padrão, permitir explicitamente
```

## A02 — Cryptographic Failures

```
O que é: Dados sensíveis expostos por criptografia fraca ou ausente.

Detectar no código:
- Senhas armazenadas em MD5 ou SHA1 sem salt
- Dados sensíveis transmitidos via HTTP
- Chaves hardcoded no código
- Algoritmos obsoletos: DES, RC4, MD5

Corrigir:
✓ TLS 1.2+ para dados em trânsito
✓ AES-256-GCM para dados em repouso
✓ Argon2id/bcrypt para senhas
✓ Chaves gerenciadas em cofre (Vault, KMS)
```

## A03 — Injection (SQL, Command, LDAP, XPath)

```
O que é: Dados de entrada interpretados como código/comando.

Detectar no código:
- Concatenação de strings em queries SQL
- os.system() com input do usuário
- eval() com input externo

Corrigir:
✓ Parameterized queries / prepared statements
✓ ORMs com binding de parâmetros
✓ subprocess com lista de argumentos (sem shell=True)
✓ Validação e sanitização de entrada
```

## A04 — Insecure Design

```
O que é: Falhas de design arquitetural, não de implementação.

Exemplos:
- Fluxo de redefinição de senha sem verificação de identidade
- Dados sensíveis em logs sem necessidade de negócio
- Ausência de rate limiting em funcionalidades críticas

Corrigir:
✓ Threat modeling no design
✓ Princípio de menor privilégio
✓ Defense in depth
✓ Secure by default
```

## A05 — Security Misconfiguration

```
O que é: Configurações padrão inseguras, features desnecessárias habilitadas.

Detectar:
- Stack traces visíveis em produção
- Credenciais padrão não alteradas
- CORS com origin: *
- Debug mode habilitado em produção
- Diretórios de listagem habilitados

Corrigir:
✓ Hardening de todos os componentes
✓ Configurações diferentes por ambiente (dev/staging/prod)
✓ Desabilitar features não usadas
✓ Headers de segurança HTTP
```

## A06 — Vulnerable and Outdated Components

```
O que é: Dependências com vulnerabilidades conhecidas.

Detectar:
- npm audit, pip-audit, mvn dependency-check
- CVEs em dependências de produção

Corrigir:
✓ Dependabot/Renovate para updates automáticos
✓ SCA no pipeline CI/CD
✓ SBOM atualizado por release
```

## A07 — Identification and Authentication Failures

```
O que é: Falhas em autenticação que permitem comprometimento de identidade.

Detectar:
- Sem MFA para operações sensíveis
- Senhas fracas permitidas
- Session tokens não invalidados no logout
- Tokens JWT sem expiração

Corrigir:
✓ MFA obrigatório para admins
✓ Política de senha forte
✓ Logout invalida sessão no servidor
✓ Tokens com expiração curta
```

## A08 — Software and Data Integrity Failures

```
O que é: Código e dados sem verificação de integridade.

Detectar:
- Dependências instaladas sem verificação de hash
- Pipeline CI/CD sem proteção contra modificação
- Deserialização de objetos não confiáveis

Corrigir:
✓ Lockfiles commitados e verificados
✓ Verificar checksums de downloads
✓ Assinar artefatos (cosign/Sigstore)
✓ Evitar deserialização de dados externos
```

## A09 — Security Logging and Monitoring Failures

```
O que é: Falta de visibilidade para detectar ataques.

Detectar:
- Logs sem eventos de autenticação/autorização
- Sem alertas para falhas repetidas
- Logs facilmente deletáveis

Corrigir:
✓ Logar autenticações, acessos a dados sensíveis, erros
✓ Logs centralizados e imutáveis
✓ Alertas para anomalias
✓ Retenção adequada (mínimo 12 meses)
```

## A10 — Server-Side Request Forgery (SSRF)

```
O que é: Servidor faz requisição para URL controlada pelo atacante.

Detectar:
- Endpoints que recebem URLs como parâmetro e fazem requisições
- Sem validação do destino da URL

Corrigir:
✓ Allowlist de URLs/domínios permitidos
✓ Bloquear metadata endpoints (169.254.169.254)
✓ Não seguir redirects automaticamente
✓ Resolver DNS em servidor separado do processamento
```

## Status de Curadoria

- **Segurança:** APPROVED_WITH_NOTES (conteúdo educativo; exemplos em ambiente controlado)
- **Licença:** REWRITTEN_ORIGINAL
- **Publicação:** OK_FOR_PUBLIC_REPO

## Observações

Referência conceitual: OWASP Top 10 2021.

Este conteúdo é uma versão autoral, defensiva e reescrita, baseada em conceitos amplamente divulgados pela OWASP para conscientização em segurança de aplicações web.

OWASP e OWASP Top 10 são iniciativas da OWASP Foundation. Consulte os materiais oficiais da OWASP para os termos aplicáveis ao conteúdo original.

Esta skill não copia o material original da OWASP; ela organiza uma revisão educativa e defensiva em linguagem própria para uso em desenvolvimento seguro.
