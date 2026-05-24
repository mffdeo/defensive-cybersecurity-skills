---
name: attack-tree-construction
description: "Construção de árvores de ataque para modelagem visual de ameaças: identificar vetores de ataque, calcular custo de ataques e priorizar controles defensivos"
category: threat-modeling
level: intermediário
license: CC-BY-4.0
version: 1.0
audit_status: APPROVED
---

# Attack Tree Construction

## Objetivo

Construir árvores de ataque para visualizar e analisar vetores de comprometimento de sistemas, calcular o custo/dificuldade de cada caminho de ataque e priorizar controles de mitigação baseados em análise de custo-benefício.

## Categoria

Threat Modeling

## Nível

Intermediário

## Quando Usar

- Para analisar como um atacante específico atingiria um objetivo
- Para comparar efetividade de controles de segurança
- Em análise de risco de sistemas críticos
- Como complemento ao STRIDE

## Procedimento Seguro

### Conceito de Árvore de Ataque

```
Estrutura:
- Nó raiz: objetivo do atacante (ex: "Obter dados de cartão")
- Nós filhos: sub-objetivos ou pré-condições
- Operadores: AND (todos filhos necessários) / OR (qualquer filho suficiente)
- Folhas: ações atômicas com atributos (custo, detectabilidade, etc.)

Exemplo de árvore simplificada:
[OBTER DADOS DE CARTÃO] (OR)
├── [Comprometer DB diretamente] (AND)
│   ├── [SQL injection na API]
│   └── [Dados não criptografados no DB]
├── [Interceptar tráfego] (AND)
│   ├── [Downgrade TLS]
│   └── [Posição de rede favorável]
└── [Comprometer credencial de DBA] (AND)
    ├── [Phishing de DBA]
    └── [Sem MFA para acesso ao DB]
```

### Atributos para Análise Quantitativa

```python
from dataclasses import dataclass
from typing import Optional, List

@dataclass
class AttackNode:
    name: str
    node_type: str  # "OR", "AND", "LEAF"
    # Atributos para folhas
    cost: Optional[float] = None          # custo estimado em $ ou horas
    probability: Optional[float] = None   # 0-1
    detectability: Optional[str] = None   # "alto", "médio", "baixo"
    children: List['AttackNode'] = None

def calculate_or_cost(node: AttackNode) -> float:
    """Para OR: custo = caminho mais barato (pior caso para defensor)."""
    if node.node_type == "LEAF":
        return node.cost or 0
    costs = [calculate_or_cost(c) for c in (node.children or [])]
    if node.node_type == "OR":
        return min(costs)  # atacante escolhe o mais barato
    else:  # AND
        return sum(costs)  # todos necessários
```

### Template de Análise

```markdown
## Árvore de Ataque: [Objetivo do Atacante]

### Perfil do Atacante
- Motivação: [financeiro / espionagem / sabotagem / hacktivismo]
- Recursos: [script kiddie / insider / grupo organizado / estado-nação]
- Tempo disponível: [horas / dias / meses]

### Caminhos de Ataque

| Caminho | Nós Necessários | Custo Estimado | Detectável? | Probabilidade |
|---------|----------------|----------------|-------------|---------------|
| Path-1  | SQLi + unencrypted DB | Baixo ($100) | Médio | Alta |
| Path-2  | TLS downgrade + MITM | Alto ($10k) | Baixo | Baixa |
| Path-3  | Phishing DBA + sem MFA | Médio ($500) | Baixo | Média |

### Caminho de Menor Resistência
Path-1 — SQL injection + dados não criptografados
→ Custo: baixo, Detectabilidade: média

### Controles por Custo-Benefício
| Controle | Caminhos Bloqueados | Custo Implementação | ROI |
|---------|--------------------|--------------------|-----|
| Parameterized queries | Path-1 | Baixo | Alto |
| Criptografia DB | Path-1 | Médio | Alto |
| MFA para DBA | Path-3 | Baixo | Alto |
| TLS 1.3 only | Path-2 | Baixo | Médio |
```

## Checklist de Segurança

- [ ] Objetivo do atacante claramente definido (não genérico)
- [ ] Todos os caminhos plausíveis identificados
- [ ] Atributos de custo e detectabilidade estimados
- [ ] Caminho de menor resistência identificado e priorizado
- [ ] Controles avaliados por custo-benefício

## Status de Curadoria

- **Segurança:** APPROVED
- **Licença:** REWRITTEN_ORIGINAL (conceito de attack trees por Bruce Schneier — domínio público)
- **Publicação:** OK_FOR_PUBLIC_REPO

## Observações

Referências: Bruce Schneier "Attack Trees" (Dr. Dobb's Journal, 1999), NIST SP 800-30, Attack Tree methodology.
