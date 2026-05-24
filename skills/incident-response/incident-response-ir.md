---
name: incident-response-incident-response
description: "Checklist e playbook completo de resposta a incidentes: classificação, comunicação, contenção, erradicação e documentação pós-incidente"
category: incident-response
level: intermediário
license: CC-BY-4.0
version: 1.0
audit_status: APPROVED
---

# Incident Response — IR Playbook

## Objetivo

Fornecer checklist e playbook completo para resposta estruturada a incidentes de segurança, cobrindo toda a cadeia: classificação, comunicação, contenção, erradicação, recuperação e relatório final.

## Categoria

Incident Response

## Nível

Intermediário

## Quando Usar

- Durante resposta ativa a qualquer incidente de segurança
- Em tabletop exercises e simulações de IR
- Para treinar novos membros do time de segurança

## Playbook Completo

### Fase 0 — Recebimento e Classificação (0-15 min)

```markdown
CHECKLIST INICIAL:
- [ ] Registrar: data/hora, quem reportou, canal, descrição inicial
- [ ] Verificar se é falso positivo (5 min de investigação rápida)
- [ ] Classificar severidade:

P1-CRÍTICO (resposta imediata, página 24h):
  ✓ Sistema crítico de produção comprometido
  ✓ Vazamento ativo de dados pessoais ou financeiros
  ✓ Ransomware em expansão
  ✓ Comprometimento de conta privilegiada (admin, root)
  
P2-ALTO (resposta em 1h):
  ✓ Comprometimento de conta não-privilegiada
  ✓ Malware detectado e contido em um endpoint
  ✓ Tentativa de acesso não autorizado detectada
  
P3-MÉDIO (resposta em 4h):
  ✓ Violação de política de segurança
  ✓ Atividade suspeita sem confirmação de comprometimento
  
P4-BAIXO (resposta em 24h):
  ✓ Scan de porta de fonte externa
  ✓ Falha de login isolada

- [ ] Notificar: IR Lead, CISO (P1/P2), Legal (se dados pessoais)
- [ ] Abrir ticket de incidente com número único
```

### Fase 1 — Investigação e Análise (15-60 min)

```markdown
- [ ] Coletar e preservar logs ANTES de qualquer ação de limpeza
- [ ] Documentar timeline de eventos (hora, ação, evidência)
- [ ] Identificar sistemas/usuários afetados
- [ ] Determinar vetor de entrada (phishing, exploit, insider, etc.)
- [ ] Avaliar extensão do comprometimento:
  - Apenas um sistema?
  - Movimento lateral detectado?
  - Dados exfiltrados? (quando, o quê, quanto)
  - Persistence mechanisms instalados?
- [ ] Atualizar severidade se necessário
```

### Fase 2 — Contenção

```markdown
Imediata (primeiros 30 min para P1):
- [ ] Isolar sistema afetado (não desligar — preservar evidências)
  Método: desconectar cabo de rede / colocar em VLAN quarentena
- [ ] Revogar credenciais comprometidas
- [ ] Bloquear IPs de C2 identificados
- [ ] Suspender processos maliciosos (se possível sem desligar)

Estratégica:
- [ ] Decidir: contenção "silenciosa" (monitorar atacante) vs remoção imediata
  - Silenciosa: útil para threat intel, mas risco de dano continuado
  - Remoção: interrompe dano mas pode alertar atacante
- [ ] Aprovar estratégia com IR Lead / CISO
```

### Fase 3 — Erradicação

```markdown
- [ ] Remover malware / artefatos do atacante
- [ ] Corrigir vulnerabilidade explorada (ANTES de reconectar)
- [ ] Resetar TODAS as credenciais que podem ter sido expostas
- [ ] Revogar todos os tokens/sessões ativas da conta comprometida
- [ ] Verificar ausência de backdoors / persistence mechanisms
  - Scheduled tasks / cron jobs não autorizados
  - Contas criadas pelo atacante
  - Chaves SSH adicionadas
  - Serviços instalados
```

### Fase 4 — Recuperação

```markdown
- [ ] Restaurar de backup íntegro (verificar hash e data do backup)
- [ ] Aplicar patches necessários antes de reconectar
- [ ] Reconectar à rede com monitoramento intensificado
- [ ] Verificar funcionamento normal
- [ ] Monitoramento por 72h: alertas para qualquer atividade incomum
- [ ] Declarar incidente como "resolvido" apenas após 72h sem reincidência
```

### Fase 5 — Documentação e Comunicação

```markdown
Durante o incidente (documentar em tempo real):
- [ ] Timeline completa: ação, responsável, timestamp
- [ ] Sistemas e dados afetados
- [ ] Ações de contenção tomadas e resultado
- [ ] Decisões tomadas e por quem

Pós-incidente (em até 5 dias úteis):
- [ ] Relatório executivo (1 página para gestão)
- [ ] Relatório técnico (detalhado para time de segurança)
- [ ] Notificações legais:
  - LGPD Art. 48: ANPD em 72h se dados pessoais afetados com risco relevante
  - Clientes: conforme orientação jurídica
- [ ] Post-mortem com time (5 Whys, sem cultura de culpa)
- [ ] Action items com owner e prazo
- [ ] Atualizar runbooks com lições aprendidas
```

## Contatos de Emergência (Template — Preencher)

```
IR Lead: [nome] [telefone] [email]
CISO: [nome] [telefone]
Legal/Compliance: [nome] [telefone]
ISP (bloqueio de IP): [número]
Cloud Provider Support: [número]
Seguros Cyber: [número da apólice] [contato]
CERT.br: cert@cert.br
```

## Status de Curadoria

- **Segurança:** APPROVED
- **Licença:** REWRITTEN_ORIGINAL (baseado em NIST SP 800-61r2, SANS IH)
- **Publicação:** OK_FOR_PUBLIC_REPO
