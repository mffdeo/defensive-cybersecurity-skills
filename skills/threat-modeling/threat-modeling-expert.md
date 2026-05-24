---
name: threat-modeling-expert
description: "Guia completo de threat modeling para identificar, analisar e priorizar ameaças em sistemas de software usando metodologias STRIDE, PASTA e MITRE ATT&CK"
category: threat-modeling
level: avançado
license: CC-BY-4.0
version: 1.0
audit_status: APPROVED
---

# Threat Modeling Expert

## Objetivo

Conduzir sessões de threat modeling estruturadas para identificar ameaças, vulnerabilidades e riscos em sistemas de software, priorizando controles de mitigação com base em impacto e probabilidade. Cobre STRIDE, PASTA, árvores de ataque e mapeamento MITRE ATT&CK.

## Categoria

Threat Modeling

## Nível

Avançado

## Quando Usar

- No design de novas funcionalidades ou sistemas (shift-left)
- Durante revisões de arquitetura de segurança
- Antes de auditorias de segurança ou lançamentos de produto
- Ao integrar novos componentes de terceiros
- Após incidentes de segurança (revisão de modelo)

## Quando NÃO Usar

- Como substituto de pentest em sistemas de produção
- Sem envolvimento de stakeholders técnicos da equipe

## Pré-requisitos

- Diagrama de arquitetura do sistema (DFD ou equivalente)
- Inventário de ativos e dados sensíveis
- Conhecimento dos fluxos de dados e pontos de integração
- Participação da equipe de desenvolvimento e arquitetura

## Entrada Esperada

- Diagrama de fluxo de dados (DFD) ou diagrama de arquitetura
- Lista de ativos e classificação de dados
- Casos de uso e perfis de usuário
- Requisitos de negócio e compliance aplicáveis

## Saída Esperada

- Registro de ameaças identificadas com severidade (CVSS ou DREAD)
- Mapeamento de controles existentes e lacunas
- Backlog de remediação priorizado
- Documentação de decisões de aceite de risco

## Procedimento Seguro

### Passo 1 — Definir o Escopo

```
1. Delimitar o sistema em análise (in-scope vs out-of-scope)
2. Identificar ativos de alto valor: dados sensíveis, secrets, funções críticas
3. Mapear usuários e perfis de confiança (usuário anônimo, autenticado, admin, sistema externo)
4. Criar DFD Nível 0 (sistema) e Nível 1 (componentes principais)
```

### Passo 2 — Decomposição do Sistema

```
Para cada componente do DFD, identificar:
- Processos: o que fazem, com que dados operam
- Stores: onde dados são armazenados (BD, cache, filesystem, logs)
- Fluxos: entre quais componentes os dados trafegam
- Trust boundaries: onde o nível de confiança muda (ex: internet → DMZ → rede interna)
```

### Passo 3 — Identificar Ameaças com STRIDE

Aplique STRIDE a cada componente/fluxo:

| Categoria | Viola | Perguntas-chave |
|-----------|-------|-----------------|
| **S**poofing | Autenticidade | Quem pode se passar por outro usuário/sistema? |
| **T**ampering | Integridade | Quem pode modificar dados em trânsito ou repouso? |
| **R**epudiation | Não-repúdio | Quem pode negar ter realizado uma ação? |
| **I**nformation Disclosure | Confidencialidade | Quem pode acessar dados não autorizados? |
| **D**enial of Service | Disponibilidade | O que pode tornar o sistema indisponível? |
| **E**levation of Privilege | Autorização | Quem pode obter permissões além do necessário? |

### Passo 4 — Avaliar e Priorizar

Para cada ameaça, calcular risco:

```
DREAD Score (1-3 cada):
  D = Damage (impacto do dano)
  R = Reproducibility (facilidade de reproduzir)
  E = Exploitability (facilidade de explorar)
  A = Affected users (quantidade afetada)
  D = Discoverability (facilidade de descobrir)

Score total = média das 5 dimensões
Alto risco: >= 2.5 | Médio: 1.5-2.4 | Baixo: < 1.5
```

### Passo 5 — Mapear Mitigações

```
Para cada ameaça com score >= 2.0:
1. Verificar se controles existentes mitigam
2. Propor controles adicionais (técnicos, processuais, detectivos)
3. Estimar esforço de implementação
4. Criar itens no backlog de segurança com prioridade
```

### Passo 6 — Documentar e Revisar

```
- Registrar em ferramenta de rastreamento (Jira, Linear, GitHub Issues)
- Documentar ameaças aceitas com justificativa e owner
- Revisar modelo a cada sprint quando componentes mudam
- Manter histórico de versões do modelo de ameaças
```

## Checklist de Segurança

- [ ] DFD completo com trust boundaries marcados
- [ ] Todos os componentes analisados com STRIDE
- [ ] Ameaças priorizadas com score de risco
- [ ] Controles existentes mapeados para cada ameaça
- [ ] Lacunas de controle documentadas como tarefas
- [ ] Ameaças aceitas com justificativa e owner
- [ ] Revisão agendada para próximos marcos do projeto

## Exemplo Seguro e Controlado

> Sistema de exemplo: API de pagamentos simplificada

```
DFD Simplificado:
[Browser] --HTTPS--> [API Gateway] --mTLS--> [Payment Service]
                                              |
                                         [Database]
                                              |
                                     [Audit Log Stream]

Trust Boundary: Internet | DMZ (API GW) | Internal (Services)

Ameaça STRIDE exemplo:
- Componente: Fluxo Browser → API Gateway
- Categoria: Spoofing
- Ameaça: Usuário não autenticado acessa endpoints protegidos
- Mitigação existente: JWT Bearer token obrigatório
- Lacuna: Sem MFA para operações de alto valor
- Ação: Implementar step-up authentication para transações > R$1000
```

## Limitações

- Threat modeling não substitui revisão de código ou pentest
- A qualidade depende do conhecimento do sistema pelos participantes
- Modelos ficam desatualizados rapidamente sem revisão contínua

## Status de Curadoria

- **Segurança:** APPROVED
- **Licença:** REWRITTEN_ORIGINAL (baseado em STRIDE/DREAD/PASTA de domínio público)
- **Publicação:** OK_FOR_PUBLIC_REPO

## Observações

Referências: STRIDE (Microsoft SDL), OWASP Threat Modeling Cheat Sheet, MITRE ATT&CK, PASTA methodology.
