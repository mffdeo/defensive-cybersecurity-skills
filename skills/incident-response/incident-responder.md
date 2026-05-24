---
name: incident-responder
description: "Guia de resposta a incidentes de segurança seguindo o framework NIST SP 800-61r2: preparação, detecção, contenção, erradicação, recuperação e lições aprendidas"
category: incident-response
level: intermediário
license: CC-BY-4.0
version: 1.0
audit_status: APPROVED
---

# Incident Responder

## Objetivo

Conduzir resposta estruturada a incidentes de segurança seguindo o framework NIST SP 800-61r2, cobrindo as 4 fases: Preparação, Detecção/Análise, Contenção/Erradicação/Recuperação e Atividade Pós-Incidente.

## Categoria

Incident Response

## Nível

Intermediário

## Quando Usar

- Durante resposta ativa a incidente de segurança
- Para treinamento e tabletop exercises
- Para estruturar capacidade de IR da organização

## Procedimento Seguro

### Fase 1 — Preparação (antes do incidente)

```
Equipe:
- Definir CISO/IR Lead, analistas técnicos, legal, comunicação
- Contatos 24x7 documentados e testados
- Treinamentos semestrais de IR

Ferramentas (pré-instalar e testar):
- SIEM com alertas configurados (MTTR < 1h para criticals)
- EDR em todos os endpoints
- Ferramenta de forense: Velociraptor, KAPE
- Canal de comunicação de crise (fora do email corporativo)

Documentação:
- Inventário de ativos críticos atualizado
- Critérios de classificação de severidade
- Runbooks por tipo de incidente (ver skill incident-runbook-templates)
- Contatos: ISP, cloud provider, CERT nacional
```

### Fase 2 — Detecção e Análise

```
Fontes de detecção:
- Alertas SIEM (automatizado)
- Relatório de usuário / helpdesk
- Alerta de parceiro / ISAC
- Bug bounty report

Classificação de severidade:
- P1 Crítico: sistema crítico comprometido, vazamento em andamento
- P2 Alto: acesso não autorizado, malware ativo
- P3 Médio: tentativa detectada, violação de política
- P4 Baixo: atividade suspeita, investigar

Ao receber alerta:
1. Verificar se é verdadeiro positivo (5 min)
2. Classificar severidade
3. Notificar IR lead
4. Abrir ticket com timestamp e evidências iniciais
5. Não tomar ações sem documentar
```

### Fase 3 — Contenção, Erradicação e Recuperação

```
Contenção (interromper dano):
- Isolamento de sistema: desconectar da rede (NÃO desligar)
- Bloquear IPs de C2 no firewall
- Suspender contas comprometidas
- Revogar tokens/sessões ativas
- Preservar logs e evidências ANTES de limpar

Erradicação (remover causa):
- Identificar root cause (vetor de entrada)
- Remover malware/artefatos do atacante
- Corrigir vulnerabilidade explorada
- Resetar credenciais comprometidas

Recuperação (retorno ao normal):
- Restaurar de backup íntegro (verificar hash)
- Aplicar patches antes de reconectar
- Monitoramento intensificado por 72h
- Validar que sistema está limpo antes de retornar para produção
```

### Fase 4 — Pós-Incidente (em até 5 dias úteis)

```
Post-mortem sem cultura de culpa:
- O que aconteceu (linha do tempo completa)
- Por que aconteceu (root cause análise — 5 Whys)
- Como foi detectado (MTTD — Mean Time to Detect)
- Como foi resolvido (MTTR — Mean Time to Respond)
- O que fazer diferente

Saídas obrigatórias:
- Relatório de incidente (para gestão, legal, reguladores se necessário)
- Action items priorizados com owner e prazo
- Atualização de runbooks com lições aprendidas
- IOCs compartilhados com ISAC/CERT se aplicável
```

## Checklist de Segurança

- [ ] Incidente documentado com timestamps desde o início
- [ ] Evidências preservadas antes de ações de limpeza
- [ ] IR Lead notificado
- [ ] Legal/Compliance consultado se dados pessoais afetados
- [ ] Ações de contenção documentadas
- [ ] Post-mortem realizado e action items criados

## Status de Curadoria

- **Segurança:** APPROVED
- **Licença:** REWRITTEN_ORIGINAL (baseado em NIST SP 800-61r2)
- **Publicação:** OK_FOR_PUBLIC_REPO

## Observações

Referências: NIST SP 800-61r2, SANS Incident Handler's Handbook, FIRST CSIRT Services Framework.
