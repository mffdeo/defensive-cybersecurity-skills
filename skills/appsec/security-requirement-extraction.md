---
name: security-requirement-extraction
description: "Extração sistemática de requisitos de segurança a partir de especificações de produto, casos de uso e modelos de ameaças usando ASVS, NIST e abuse cases"
category: appsec
level: intermediário
license: CC-BY-4.0
version: 1.0
audit_status: APPROVED
---

# Security Requirement Extraction

## Objetivo

Extrair requisitos de segurança concretos e testáveis a partir de especificações de produto, casos de uso e resultados de threat modeling, garantindo que segurança seja incorporada desde o início do desenvolvimento.

## Categoria

AppSec / Requirements Engineering

## Nível

Intermediário

## Quando Usar

- No início de um projeto ou sprint de desenvolvimento
- Durante refinamento de backlog com foco em segurança
- Após sessões de threat modeling
- Ao adaptar padrões (OWASP ASVS, NIST) ao contexto do projeto

## Procedimento Seguro

### Técnica 1 — Abuse Cases (inverso de use cases)

```markdown
Para cada caso de uso normal, criar o caso de abuso correspondente:

Caso de uso: "Usuário faz login com email e senha"
↓
Abuse cases:
- Atacante tenta força bruta de senha (sem rate limiting)
- Atacante enumera emails válidos pela mensagem de erro
- Atacante reutiliza credenciais vazadas de outro serviço
- Atacante intercepta credenciais se transmitidas sem TLS

→ Requisitos derivados:
- SEC-001: O sistema deve limitar tentativas de login a 5 por minuto por IP
- SEC-002: Mensagens de erro de login não devem distinguir email inválido de senha errada
- SEC-003: O sistema deve verificar credenciais contra bases de vazamentos (HaveIBeenPwned)
- SEC-004: Todas as comunicações devem usar TLS 1.2 ou superior
```

### Técnica 2 — OWASP ASVS Mapeamento

```markdown
Para o nível de verificação adequado (L1/L2/L3), selecionar requisitos ASVS aplicáveis:

Exemplo — Sistema web com autenticação (ASVS L2):
V2.1.1: Senhas com >= 12 caracteres
V2.1.2: Não bloquear caracteres especiais em senhas
V2.1.3: Não restringir comprimento máximo de senha
V2.2.1: Implementar MFA para contas com acesso a dados sensíveis
V3.3.1: Session timeout de inatividade <= 30 minutos
V3.4.1: Cookies de sessão com atributo Secure
V3.4.2: Cookies de sessão com atributo HttpOnly
V3.4.5: Cookies de sessão com atributo SameSite

→ Cada item vira um acceptance criterion testável
```

### Técnica 3 — Requisitos por Categoria de Dado

```markdown
Para cada tipo de dado sensível no sistema, definir requisitos:

Dados Pessoais (LGPD):
- SEC-020: Dados pessoais coletados apenas com base legal documentada
- SEC-021: Usuário pode solicitar exportação de seus dados (data portability)
- SEC-022: Usuário pode solicitar exclusão de seus dados
- SEC-023: Dados pessoais não transmitidos a terceiros sem consentimento

Dados Financeiros (PCI DSS):
- SEC-030: PAN (número de cartão) mascara ao exibir (apenas últimos 4 dígitos)
- SEC-031: CVV não armazenado após autorização
- SEC-032: PAN criptografado com AES-256 se armazenado

Credenciais:
- SEC-040: Senhas armazenadas com Argon2id ou bcrypt (cost factor >= 12)
- SEC-041: Reset tokens com 256 bits de entropia, expiração de 1 hora
```

### Formato Padrão de Requisito

```markdown
**ID:** SEC-NNN
**Título:** [descrição curta]
**Categoria:** [Autenticação/Autorização/Dados/Rede/etc.]
**Origem:** [ASVS V2.1.1 / Threat model ameaça X / LGPD Art. 18]
**Prioridade:** [Must Have / Should Have / Nice to Have]
**Critério de Aceitação:** [condição mensurável e testável]
**Teste:** [como verificar em QA ou security review]
**Owner:** [equipe responsável]
```

## Checklist de Cobertura

- [ ] Abuse cases criados para fluxos críticos (login, pagamento, admin)
- [ ] ASVS L1/L2 revisado e aplicável mapeado ao backlog
- [ ] Dados sensíveis identificados com requisitos por categoria
- [ ] Requisitos com critérios de aceitação testáveis
- [ ] Requisitos revisados com time de QA para viabilidade de teste
- [ ] Requisitos no backlog com prioridade e owner

## Status de Curadoria

- **Segurança:** APPROVED
- **Licença:** REWRITTEN_ORIGINAL (baseado em OWASP ASVS, abuse case methodology)
- **Publicação:** OK_FOR_PUBLIC_REPO
