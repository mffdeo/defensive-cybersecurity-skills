# Modelo Padrão de Skill

Use este template para criar ou reescrever skills. Preencha todas as seções.

---

```markdown
---
name: nome-da-skill-em-kebab-case
description: "Uma linha descrevendo o que a skill faz"
category: appsec | cloud-security | compliance | devsecops | forensics | iam | incident-response | secure-coding | supply-chain-security | threat-modeling | general
level: iniciante | intermediário | avançado
author: seu-nome-ou-alias
license: CC-BY-4.0
version: 1.0
audit_status: APPROVED | APPROVED_WITH_NOTES | NEEDS_REVIEW
---

# Nome da Skill

## Objetivo

Descreva em 2-3 frases o que esta skill faz e qual problema defensivo ela resolve.

## Categoria

Categoria principal (ex: AppSec, DevSecOps, Threat Modeling)

## Nível

Iniciante / Intermediário / Avançado

## Quando Usar

- Liste os cenários onde esta skill é aplicável
- Seja específico sobre o contexto de uso

## Quando NÃO Usar

- Liste restrições claras
- Inclua: "Nunca use em sistemas de terceiros sem autorização formal escrita"

## Pré-requisitos

- Ferramentas necessárias
- Conhecimento prévio requerido
- Ambiente necessário (laboratório isolado, permissão, etc.)

## Entrada Esperada

Descreva o que o usuário deve fornecer:
- Tipo de sistema/aplicação
- Arquivos, URLs ou configurações necessárias

## Saída Esperada

Descreva o que a skill produzirá:
- Relatórios, logs, configurações corrigidas, etc.

## Procedimento Seguro

### Passo 1 — [Nome do passo]

Descreva a ação. Use exemplos com hosts fictícios (localhost, 192.168.1.x, example.internal).

### Passo 2 — [Nome do passo]

Continue descrevendo os passos seguintes.

## Checklist de Segurança

- [ ] Estou em ambiente autorizado (meu sistema, laboratório ou autorização escrita)
- [ ] Não vou executar isso contra sistemas de produção sem janela de manutenção
- [ ] Tenho backup ou snapshot antes de fazer alterações
- [ ] [Itens específicos da skill]

## Exemplo Seguro e Controlado

> **Ambiente:** localhost / DVWA / WebGoat / máquina virtual local

\`\`\`bash
# Exemplo com host fictício — nunca use contra sistemas reais sem autorização
exemplo-de-comando --target localhost --output resultado.txt
\`\`\`

## Limitações

- O que esta skill NÃO cobre
- Casos extremos não tratados
- Dependências de ambiente

## Status de Curadoria

- **Segurança:** APPROVED
- **Licença:** REWRITTEN_ORIGINAL (conteúdo autoral)
- **Publicação:** OK_FOR_PUBLIC_REPO

## Observações

Notas adicionais, referências, links para documentação oficial.
```
