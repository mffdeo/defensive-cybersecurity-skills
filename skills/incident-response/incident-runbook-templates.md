---
name: incident-runbook-templates
description: "Templates de runbooks para resposta a incidentes de segurança: data breach, ransomware, DDoS, comprometimento de credenciais e intrusão em cloud"
category: incident-response
level: intermediário
license: CC-BY-4.0
version: 1.0
audit_status: APPROVED
---

# Incident Runbook Templates

## Objetivo

Fornecer templates estruturados de runbooks para os tipos mais comuns de incidentes de segurança, garantindo resposta consistente, coordenada e documentada.

## Categoria

Incident Response

## Nível

Intermediário

## Quando Usar

- Para preparar sua equipe antes que incidentes ocorram
- Como base para criação de runbooks específicos da sua organização
- Durante treinamentos de IR (tabletop exercises)
- Como checklist durante resposta ativa a incidentes

## Quando NÃO Usar

- Como único guia durante incidentes críticos sem adaptação ao contexto organizacional

## Pré-requisitos

- Time de resposta a incidentes definido (IR Team)
- Ferramentas básicas de IR disponíveis (SIEM, EDR, forensics)
- Canais de comunicação de crise estabelecidos
- Playbook aprovado pela gestão

## Template 1 — Comprometimento de Credenciais

```markdown
# RUNBOOK: Comprometimento de Credenciais
Severidade: ALTA | Tempo de resposta alvo: 1 hora

## DETECÇÃO
- Alerta SIEM: login de IP incomum / geolocalização inesperada
- Alerta: múltiplas tentativas falhas seguidas de sucesso
- Usuário reportou acesso não autorizado

## CONTENÇÃO IMEDIATA (primeiros 15 min)
- [ ] Forçar logout de todas as sessões ativas do usuário afetado
- [ ] Invalidar/revogar todos os tokens do usuário
- [ ] Resetar senha imediatamente (token de reset enviado para email verificado)
- [ ] Verificar e revogar MFA devices associados
- [ ] Bloquear temporariamente o IP de origem suspeita

## INVESTIGAÇÃO (15-60 min)
- [ ] Extrair logs de autenticação das últimas 24h
- [ ] Identificar todas as ações realizadas com as credenciais comprometidas
- [ ] Verificar criação de novas credenciais ou modificações de permissão
- [ ] Analisar se outros usuários foram afetados

## ERRADICAÇÃO
- [ ] Remover acessos criados pelo atacante
- [ ] Reverter configurações modificadas
- [ ] Verificar ausência de backdoors ou tokens persistentes

## RECUPERAÇÃO
- [ ] Notificar usuário afetado e instruir sobre novas credenciais
- [ ] Habilitar MFA obrigatório
- [ ] Monitoramento intensificado por 72h

## COMUNICAÇÃO
- Legal/Compliance: notificar se dados pessoais foram acessados (LGPD Art. 48)
- Usuários afetados: notificar dentro de 72h se breach confirmado
- Gestão: relatório de impacto em 24h
```

## Template 2 — Ransomware

```markdown
# RUNBOOK: Ataque de Ransomware
Severidade: CRÍTICA | Tempo de resposta alvo: 30 minutos

## CONTENÇÃO IMEDIATA (primeiros 30 min)
- [ ] ISOLAMENTO: desconectar sistema afetado da rede (não desligar)
- [ ] Identificar e isolar outros sistemas com arquivos criptografados
- [ ] Bloquear no firewall: C2 IPs identificados, tráfego SMB externo
- [ ] Suspender contas de usuário comprometidas
- [ ] NÃO PAGAR O RESGATE sem consultar jurídico e CSIRT

## INVESTIGAÇÃO
- [ ] Identificar vetor de entrada (phishing, RDP exposto, exploit)
- [ ] Determinar variant do ransomware (submeter hash ao ID Ransomware)
- [ ] Mapear extensão do comprometimento (quantos sistemas)
- [ ] Verificar status dos backups (offline, testados, íntegros)

## ERRADICAÇÃO
- [ ] Formatar sistemas afetados (não confiar em limpeza parcial)
- [ ] Corrigir vetor de entrada antes de restaurar
- [ ] Resetar TODAS as credenciais (supor dump de hashes)

## RECUPERAÇÃO
- [ ] Restaurar de backup conhecido bom (testar integridade antes)
- [ ] Restaurar sistemas críticos primeiro (priorizar por BCP)
- [ ] Monitoramento intensificado pós-restauração

## COMUNICAÇÃO
- ANPD: notificar se dados pessoais afetados (prazo legal)
- Clientes: somente após aprovação jurídica
- Seguros: acionar apólice cyber se existente
```

## Template 3 — Exposição de Dados (Data Breach)

```markdown
# RUNBOOK: Exposição de Dados
Severidade: ALTA/CRÍTICA | Tempo de resposta alvo: 2 horas

## CONTENÇÃO
- [ ] Identificar e fechar ponto de exposição (endpoint, bucket S3 público, etc.)
- [ ] Revogar acessos externos se aplicável
- [ ] Preservar logs (não apagar — evidência legal)

## INVESTIGAÇÃO
- [ ] Determinar quais dados foram expostos (tipo, volume, sensibilidade)
- [ ] Identificar período de exposição
- [ ] Verificar se houve download/exfiltração (logs de acesso)
- [ ] Identificar titulares dos dados afetados

## NOTIFICAÇÃO LEGAL
- [ ] LGPD Art. 48: notificar ANPD em até 72h se risco relevante
- [ ] Preparar comunicação para titulares afetados
- [ ] Documento de análise de impacto (DPIA)

## LIÇÕES APRENDIDAS
- [ ] Root cause analysis documentado
- [ ] Controles corretivos implementados
- [ ] Atualizar classificação de dados e controles de acesso
```

## Checklist Geral de IR

- [ ] Equipe de resposta notificada e mobilizada
- [ ] Canal de comunicação seguro estabelecido (não email corporativo se comprometido)
- [ ] Evidências preservadas com chain of custody
- [ ] Decisões documentadas com timestamp
- [ ] Gestão e jurídico informados
- [ ] Pós-incidente: relatório e lições aprendidas em 5 dias úteis

## Status de Curadoria

- **Segurança:** APPROVED
- **Licença:** REWRITTEN_ORIGINAL (baseado em NIST SP 800-61r2, SANS IH)
- **Publicação:** OK_FOR_PUBLIC_REPO

## Observações

Referências: NIST SP 800-61r2, SANS Incident Handler's Handbook, LGPD Art. 48, ENISA Incident Handling Guidelines.
