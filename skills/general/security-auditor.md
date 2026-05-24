---
name: security-auditor
description: "Guia de condução de auditorias de segurança: escopo, metodologia, coleta de evidências, documentação de findings e relatório executivo"
category: general
level: avançado
license: CC-BY-4.0
version: 1.0
audit_status: APPROVED
---

# Security Auditor

## Objetivo

Conduzir auditorias de segurança estruturadas em aplicações, infraestrutura ou processos, produzindo evidências, relatório técnico e executivo com findings priorizados e recomendações acionáveis.

## Categoria

Auditoria de Segurança

## Nível

Avançado

## Quando Usar

- Auditorias periódicas de segurança
- Due diligence de aquisições
- Preparação para certificações (ISO 27001, SOC 2, PCI)
- Revisão pós-incidente

## Procedimento Seguro

### Fase 1 — Preparação

```
1. Definir escopo: o que está in-scope e out-of-scope (documentar)
2. Obter autorização formal por escrito (data, assinaturas, responsáveis)
3. Definir janela de auditoria (datas e horários)
4. Coletar documentação existente: arquitetura, políticas, controles
5. Preparar ambiente de auditoria (VPN, acessos de leitura, ferramentas)
```

### Fase 2 — Coleta de Evidências

```
Revisão de documentação:
- Políticas e procedimentos de segurança (existem e estão atualizados?)
- Inventário de ativos
- Registros de treinamento de segurança
- Relatórios de auditorias anteriores
- Logs de acesso (amostras)

Revisão técnica (somente leitura):
- Configurações de firewall e segmentação
- Configurações de sistemas críticos
- Controles de acesso e revisões de acesso
- Logs de autenticação e autorização
- Status de patches
- Resultados de vulnerability scans

Entrevistas:
- CISO / Responsável de segurança
- Administradores de sistema
- Desenvolvedores (práticas de desenvolvimento seguro)
- Usuários finais (treinamentos, conscientização)
```

### Fase 3 — Análise e Classificação de Findings

```
Classificação de severity:
- Crítico: exploração imediata possível, impacto catastrófico
- Alto: exploração provável, impacto significativo
- Médio: requer condições adicionais, impacto moderado
- Baixo: dificilmente explorado, impacto limitado
- Informativo: boas práticas, sem risco direto

Para cada finding documentar:
- ID único (AUDIT-2026-001)
- Título descritivo
- Descrição técnica
- Evidência (screenshot, log, configuração)
- Risco (probabilidade × impacto)
- Recomendação específica
- Referência (CIS, NIST, OWASP, CVE)
- Owner sugerido para remediação
```

### Fase 4 — Relatório

```
Estrutura do relatório:
1. Resumo Executivo (não técnico, para gestão)
   - Score geral de maturidade
   - Top 3 riscos
   - Prazo sugerido para remediação
   
2. Escopo e metodologia

3. Findings detalhados (por severidade)
   - Cada finding com evidência
   
4. Recomendações consolidadas
   - Quick wins (< 1 semana)
   - Curto prazo (1 mês)
   - Médio prazo (3-6 meses)
   - Longo prazo (> 6 meses)
   
5. Comparação com auditoria anterior (se existir)
```

## Checklist de Auditoria

- [ ] Autorização formal obtida e documentada
- [ ] Escopo delimitado e aceito pelas partes
- [ ] Todas as evidências coletadas com data/hora
- [ ] Findings verificados antes de reportar (sem falsos positivos)
- [ ] Relatório revisado por pares antes de entrega
- [ ] Dados coletados tratados com confidencialidade

## Status de Curadoria

- **Segurança:** APPROVED
- **Licença:** REWRITTEN_ORIGINAL (baseado em ISO 27001, NIST SP 800-53)
- **Publicação:** OK_FOR_PUBLIC_REPO
