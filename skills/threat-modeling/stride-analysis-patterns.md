---
name: stride-analysis-patterns
description: "Aplicação sistemática da metodologia STRIDE para análise de ameaças em sistemas de software com templates e exemplos práticos"
category: threat-modeling
level: intermediário
license: CC-BY-4.0
version: 1.0
audit_status: APPROVED
---

# STRIDE Analysis Patterns

## Objetivo

Aplicar a metodologia STRIDE (Spoofing, Tampering, Repudiation, Information Disclosure, Denial of Service, Elevation of Privilege) de forma sistemática em componentes de sistemas para identificar ameaças e mapear controles de mitigação.

## Categoria

Threat Modeling

## Nível

Intermediário

## Quando Usar

- Em sessões de threat modeling de funcionalidades novas
- Na revisão de arquitetura de sistemas existentes
- Como parte do SDL (Secure Development Lifecycle)
- Em Design Reviews antes de iniciar desenvolvimento

## Procedimento Seguro

### Aplicar STRIDE por Elemento de DFD

**PROCESSOS** (executam lógica):
```
S - Spoofing: O processo pode se passar por outro? Validar identidade do chamador.
T - Tampering: Dados de entrada podem ser alterados? Validar e sanitizar.
R - Repudiation: Ações do processo são auditadas? Implementar logging imutável.
I - Info Disclosure: O processo expõe dados além do necessário? Minimizar exposição.
D - DoS: O processo pode ser sobrecarregado? Implementar rate limiting e timeouts.
E - EoP: O processo pode ser usado para escalar privilégios? Validar autorização.
```

**FLUXOS DE DADOS** (dados em trânsito):
```
S - Spoofing: A origem do dado é autenticada? Usar TLS mútuo ou assinatura.
T - Tampering: O dado pode ser alterado em trânsito? Usar TLS + integridade.
R - Repudiation: O envio é auditado? Logar emissor, receptor, timestamp.
I - Info Disclosure: O dado está criptografado? Exigir TLS 1.2+.
D - DoS: O fluxo pode ser interrompido ou sobrecarregado? Circuit breakers.
E - EoP: O dado carrega informações que permitem escalada? Validar tokens.
```

**DATA STORES** (dados em repouso):
```
S - Spoofing: O acesso é autenticado? Credenciais únicas por serviço.
T - Tampering: Os dados podem ser alterados? RBAC + auditoria de writes.
R - Repudiation: Alterações são auditadas? Log de modificações imutável.
I - Info Disclosure: Dados sensíveis estão criptografados? AES-256 em repouso.
D - DoS: O store pode ser sobrecarregado? Limitar queries, usar caching.
E - EoP: Acesso ao store dá privilégios? Limitar via service account.
```

### Template de Registro de Ameaça

```markdown
**ID:** STRIDE-001
**Componente:** [nome do componente/fluxo]
**Categoria STRIDE:** [S/T/R/I/D/E]
**Ameaça:** [Descrição da ameaça em uma frase]
**Condição:** [Quando esta ameaça é possível]
**Impacto:** [Alto/Médio/Baixo]
**Probabilidade:** [Alta/Média/Baixa]
**Risco:** [Impacto × Probabilidade]
**Controles Existentes:** [O que já mitiga]
**Lacuna:** [O que falta]
**Ação:** [Tarefa específica de remediação]
**Owner:** [Responsável]
**Prazo:** [Data alvo]
```

### Exemplo Prático

```
Sistema: API de autenticação
Componente: Endpoint POST /auth/login

STRIDE-001: Spoofing
- Ameaça: Atacante se passa por usuário legítimo com credenciais roubadas
- Controle existente: validação de senha com bcrypt
- Lacuna: sem MFA, sem detecção de anomalia de localização
- Ação: implementar TOTP MFA como opção obrigatória para admins

STRIDE-002: Denial of Service
- Ameaça: Brute force de credenciais satura o endpoint
- Controle existente: nenhum
- Lacuna: ausência de rate limiting
- Ação: implementar rate limiting 5 tentativas/min por IP + 20/hora por usuário
```

## Checklist de Segurança

- [ ] STRIDE aplicado a todos os componentes do DFD
- [ ] Cada ameaça registrada com ID, risco, owner e prazo
- [ ] Controles existentes mapeados para cada ameaça
- [ ] Ameaças com risco Alto priorizadas no backlog
- [ ] Modelo revisado após mudanças arquiteturais

## Status de Curadoria

- **Segurança:** APPROVED
- **Licença:** REWRITTEN_ORIGINAL (STRIDE é metodologia Microsoft/domínio público)
- **Publicação:** OK_FOR_PUBLIC_REPO

## Observações

Referências: Microsoft SDL STRIDE, OWASP Threat Modeling Cheat Sheet, Adam Shostack "Threat Modeling: Designing for Security".
