---
name: security-bluebook-builder
description: "Template e processo para construir o Security Bluebook de uma organização: políticas, controles, runbooks e documentação de postura de segurança"
category: general
level: avançado
license: CC-BY-4.0
version: 1.0
audit_status: APPROVED
---

# Security Bluebook Builder

## Objetivo

Construir o Security Bluebook (livro azul de segurança) de uma organização — documento central que consolida políticas de segurança, inventário de controles, runbooks, contatos de emergência e postura de segurança. Referência essencial para times de segurança e gestão.

## Categoria

Security Documentation / Governance

## Nível

Avançado

## Quando Usar

- Ao estruturar capacidade de segurança em organização nova ou em crescimento
- Ao se preparar para auditorias de compliance
- Ao integrar novos membros do time de segurança
- Após incidentes que revelaram lacunas de documentação

## Estrutura do Security Bluebook

### Seção 1 — Governança e Organização

```markdown
## 1.1 Responsáveis de Segurança
- CISO: [Nome, email, telefone]
- IR Lead: [Nome, email, telefone]
- Legal/Compliance: [Nome, email]
- Escalação de emergência: [protocolo]

## 1.2 Comitê de Segurança
- Membros, frequência de reuniões, responsabilidades

## 1.3 Políticas em Vigor
| Política | Versão | Última revisão | Owner | Localização |
|----------|---------|----------------|-------|-------------|
| Política de Segurança da Informação | 2.1 | 2026-01 | CISO | [link] |
| Política de Controle de Acesso | 1.3 | 2025-09 | IAM Team | [link] |
| Política de Resposta a Incidentes | 1.5 | 2026-01 | IR Lead | [link] |
```

### Seção 2 — Inventário de Ativos e Controles

```markdown
## 2.1 Ativos Críticos
| Ativo | Classificação | Owner | Sistema de Backup | DR/RTO |
|-------|--------------|-------|-------------------|--------|
| BD de clientes | Crítico | DBA Team | S3 + RDS snapshots | 4h |
| API de pagamentos | Crítico | Payment Team | Multi-region | 1h |

## 2.2 Controles Implementados
| Domínio | Controle | Status | Ferramenta | Frequência Revisão |
|---------|----------|--------|------------|-------------------|
| IAM | MFA para todos os admins | ✅ Ativo | Okta | Trimestral |
| Endpoints | EDR em todos workstations | ✅ Ativo | CrowdStrike | Mensal |
| Rede | IDS/IPS perimetral | ✅ Ativo | Suricata | Semanal |
| AppSec | SAST em CI/CD | ✅ Ativo | Semgrep | Diário |
| Dados | Criptografia em repouso | ✅ Ativo | AWS KMS | — |
```

### Seção 3 — Runbooks de Resposta a Incidentes

```markdown
## 3.1 Índice de Runbooks
| Tipo de Incidente | Link | Última atualização |
|-------------------|------|-------------------|
| Comprometimento de credenciais | [link] | 2026-03 |
| Ransomware | [link] | 2026-01 |
| Data breach | [link] | 2026-02 |
| DDoS | [link] | 2025-11 |
| Malware detectado | [link] | 2026-01 |

## 3.2 Contatos de Emergência
- ISP (bloqueio de IP): [número]
- AWS Support: [número + case portal]
- CERT.br: cert@cert.br
- Seguradora Cyber: [número da apólice + contato]
- Jurídico: [contato 24h]
```

### Seção 4 — Postura de Segurança e Métricas

```markdown
## 4.1 Score de Maturidade (CMMI 1-5)
| Domínio | Score | Meta | Próxima Revisão |
|---------|-------|------|----------------|
| Governança | 3 | 4 | Q3 2026 |
| Técnico | 4 | 4 | Q2 2026 |
| Pessoas | 2 | 3 | Q4 2026 |

## 4.2 KPIs de Segurança
- MTTD (Mean Time to Detect): 4h (meta: 2h)
- MTTR (Mean Time to Respond): 8h (meta: 4h)
- % patches críticos aplicados em 30 dias: 95%
- Cobertura MFA admins: 100%
```

### Seção 5 — Calendário de Segurança

```markdown
## Atividades Recorrentes
| Atividade | Frequência | Responsável | Próxima ocorrência |
|-----------|-----------|-------------|-------------------|
| Revisão de acessos IAM | Trimestral | IAM Team | 2026-07-01 |
| Pentest externo | Anual | CISO | 2026-10-01 |
| Tabletop exercise IR | Semestral | IR Lead | 2026-08-01 |
| Treinamento de segurança | Anual | Security Team | 2026-09-01 |
| Revisão de políticas | Anual | CISO | 2027-01-01 |
```

## Checklist de Completude

- [ ] Todos os responsáveis e contatos atualizados
- [ ] Inventário de ativos críticos completo
- [ ] Controles mapeados com status real (não aspiracional)
- [ ] Runbooks testados em tabletop exercise
- [ ] Métricas e KPIs definidos e mensuráveis
- [ ] Documento revisado pela gestão

## Status de Curadoria

- **Segurança:** APPROVED
- **Licença:** REWRITTEN_ORIGINAL (template próprio de governance)
- **Publicação:** OK_FOR_PUBLIC_REPO
