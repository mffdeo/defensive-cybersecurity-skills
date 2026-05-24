---
name: security-compliance-compliance-check
description: "Verificação de conformidade de segurança contra frameworks: ISO 27001, NIST CSF, CIS Controls e LGPD com checklists e scoring automatizado"
category: compliance
level: intermediário
license: CC-BY-4.0
version: 1.0
audit_status: APPROVED
---

# Security Compliance Check

## Objetivo

Verificar conformidade de segurança da organização contra frameworks reconhecidos (ISO 27001, NIST CSF, CIS Controls v8, LGPD) gerando score de maturidade e roadmap de remediação.

## Categoria

Compliance / Governance

## Nível

Intermediário

## Quando Usar

- Auditorias periódicas de compliance
- Preparação para certificações
- Revisão de postura de segurança anual

## Procedimento Seguro

### Framework 1 — CIS Controls v8 (Tecnologia)

Verificar controles de Implementação Grupo 1 (IG1 — essencial para toda organização):

```markdown
CIG 1 — Inventário e Controle de Ativos de Hardware
- [ ] 1.1 Inventário de ativos atualizado (hardware, VMs, cloud)
- [ ] 1.2 Inventário inclui: owner, criticidade, localização

CIG 2 — Inventário e Controle de Software
- [ ] 2.1 Inventário de software autorizado
- [ ] 2.2 Software não autorizado bloqueado

CIG 3 — Proteção de Dados
- [ ] 3.1 Processo de classificação de dados documentado
- [ ] 3.2 Dados sensíveis identificados e protegidos

CIG 4 — Configuração Segura
- [ ] 4.1 Hardening de sistemas (baselines documentados)
- [ ] 4.2 Processo para configurações seguras de cloud

CIG 5 — Gestão de Contas
- [ ] 5.1 Inventário de contas (usuários, serviços, admin)
- [ ] 5.2 MFA para contas admin
- [ ] 5.3 Contas inativas desabilitadas em 45 dias

CIG 6 — Gestão de Acesso
- [ ] 6.1 Princípio de menor privilégio aplicado
- [ ] 6.2 Processo de revisão de acessos (trimestral)
```

### Framework 2 — LGPD (Lei Geral de Proteção de Dados)

```markdown
Artigo 46 — Medidas de Segurança
- [ ] Inventário de dados pessoais tratados (mapa de dados)
- [ ] Base legal documentada para cada tratamento
- [ ] Medidas técnicas de proteção: criptografia, controle de acesso, logs

Artigo 48 — Comunicação de Incidentes
- [ ] Processo de notificação ANPD (prazo: 72h para risco relevante)
- [ ] Processo de comunicação a titulares afetados
- [ ] Registro de incidentes mantido

Artigo 37 — Registro de Operações
- [ ] Registro de atividades de tratamento de dados pessoais
- [ ] DPO (Encarregado) nomeado (obrigatório para certos casos)

Artigo 18 — Direitos dos Titulares
- [ ] Processo para responder a pedidos de acesso (15 dias)
- [ ] Processo para exclusão de dados pessoais
- [ ] Processo para portabilidade de dados
```

### Framework 3 — NIST CSF (Cybersecurity Framework)

```markdown
IDENTIFY (ID):
- [ ] ID.AM: Inventário de ativos e riscos
- [ ] ID.GV: Política de segurança aprovada pela liderança

PROTECT (PR):
- [ ] PR.AC: Controles de acesso implementados
- [ ] PR.DS: Dados protegidos em repouso e trânsito
- [ ] PR.IP: Configurações seguras e gerenciamento de patches

DETECT (DE):
- [ ] DE.AE: Eventos de segurança monitorados
- [ ] DE.CM: SIEM/EDR funcionando com alertas

RESPOND (RS):
- [ ] RS.RP: Plano de resposta a incidentes testado
- [ ] RS.CO: Processo de comunicação de incidentes

RECOVER (RC):
- [ ] RC.RP: Plano de recuperação documentado e testado
- [ ] RC.IM: Lições aprendidas incorporadas
```

### Score de Maturidade

```
Para cada controle: 0 = Não existe | 1 = Parcial | 2 = Completo

Score por categoria = soma(controles) / (2 × total_controles) × 100%

Escala:
< 40%: Inicial — ação urgente
40-60%: Em desenvolvimento
60-80%: Definido
> 80%: Gerenciado / Otimizado
```

## Status de Curadoria

- **Segurança:** APPROVED
- **Licença:** REWRITTEN_ORIGINAL (frameworks são padrões públicos)
- **Publicação:** OK_FOR_PUBLIC_REPO

## Observações

Referências: CIS Controls v8, NIST CSF v1.1/2.0, LGPD (Lei 13.709/2018), ISO/IEC 27001:2022.
