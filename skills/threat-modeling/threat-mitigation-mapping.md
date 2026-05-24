---
name: threat-mitigation-mapping
description: "Mapeamento de ameaças para controles de mitigação usando MITRE ATT&CK, D3FEND e NIST SP 800-53 para construir uma estratégia de defesa em profundidade"
category: threat-modeling
level: avançado
license: CC-BY-4.0
version: 1.0
audit_status: APPROVED
---

# Threat Mitigation Mapping

## Objetivo

Mapear ameaças identificadas (STRIDE, árvores de ataque ou threat intel) para controles de mitigação específicos usando MITRE ATT&CK, MITRE D3FEND e NIST SP 800-53, construindo uma estratégia de defesa em profundidade.

## Categoria

Threat Modeling

## Nível

Avançado

## Quando Usar

- Após sessão de threat modeling para transformar ameaças em controles concretos
- Ao mapear TTPs de threat actors para gaps defensivos
- Para justificar investimentos em controles de segurança
- Na preparação de red/blue team exercises

## Procedimento Seguro

### Framework 1 — MITRE ATT&CK para Defesa

```markdown
Para cada TTP identificado no MITRE ATT&CK:
1. Identificar subtécnica específica (T1190.001, etc.)
2. Verificar "Detections" e "Mitigations" na página da técnica
3. Mapear para controles existentes e gaps

Exemplo: T1566.001 — Spearphishing com Attachment
→ Mitigações ATT&CK:
  - M1049: Antivirus/Antimalware
  - M1031: Network Intrusion Prevention
  - M1017: User Training
  - M1021: Restrict Web-Based Content (email filtering)
→ Detecções:
  - D3-EDA: Email Analysis
  - D3-PHD: Phishing Indicator Detection
→ Gap identificado: sem email sandbox (Proofpoint/Defender ATP)
→ Ação: avaliar implementação de sandbox de email
```

### Framework 2 — MITRE D3FEND para Controles Técnicos

```markdown
D3FEND Técnicas Defensivas por Categoria:

HARDEN (Endurecer):
- D3-OSE: Operating System Enhancement → CIS Benchmarks
- D3-FE: File Encryption → BitLocker, dm-crypt
- D3-HBPI: Hardware-Based Process Isolation → hypervisor

DETECT (Detectar):
- D3-NTA: Network Traffic Analysis → Suricata, Zeek
- D3-PCSV: Process Command-Line Validation → EDR
- D3-UAA: User Account Authentication → SIEM alertas de login

ISOLATE (Isolar):
- D3-NET: Network Segmentation → VLANs, micro-segmentação
- D3-EI: Executable Isolation → containers, AppArmor

DECEIVE (Enganar):
- D3-HNI: Honeynet → honeypots para detectar lateralização
```

### Matriz de Mapeamento

```markdown
| Ameaça | TTP (ATT&CK) | Controle Existente | Gap | Ação | Prioridade |
|--------|--------------|-------------------|-----|------|-----------|
| Phishing | T1566.001 | Email filtering (básico) | Sem sandbox | Implementar email sandbox | Alta |
| Credential stuffing | T1110.004 | Rate limiting por IP | Sem MFA | Habilitar MFA | Alta |
| Lateral movement | T1021.001 | Segmentação básica | RDP entre workstations | Bloquear RDP entre workstations | Média |
| Data exfiltration | T1041 | DLP básico | Sem monitoramento DNS | Implementar DNS monitoring | Alta |
| Persistence via registry | T1547.001 | EDR (básico) | Sem alertas de Run keys | Configurar alerta SIEM | Média |
```

### Priorização com MITRE Shield (Active Defense)

```markdown
Para ameaças de alto risco, considerar defesa ativa:
- Honeytoken: arquivo "passwords.xlsx" monitorado
- Honeynet: segmento de rede com sistemas atrativos monitorados
- Credential lure: conta "admin_backup" monitorada para uso

Estas técnicas detectam intrusos que já passaram pelos controles preventivos.
```

## Checklist de Segurança

- [ ] Todas as ameaças do threat model mapeadas para TTPs ATT&CK
- [ ] Controles existentes mapeados (não assumir que existem)
- [ ] Gaps identificados e priorizados
- [ ] Ações concretas criadas no backlog de segurança
- [ ] Revisão da matriz a cada quarter

## Status de Curadoria

- **Segurança:** APPROVED
- **Licença:** REWRITTEN_ORIGINAL (MITRE ATT&CK e D3FEND são de domínio público — CC BY 4.0)
- **Publicação:** OK_FOR_PUBLIC_REPO

## Observações

Referências: MITRE ATT&CK (attack.mitre.org), MITRE D3FEND (d3fend.mitre.org), NIST SP 800-53 Rev 5.
