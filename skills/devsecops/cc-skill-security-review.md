---
name: cc-skill-security-review
description: "Skill de revisão de segurança para Claude Code: análise de diff/PR, identificação de vulnerabilidades no código e geração de relatório de segurança"
category: devsecops
level: intermediário
license: CC-BY-4.0
version: 1.0
audit_status: APPROVED
---

# CC Skill — Security Review

## Objetivo

Conduzir revisão de segurança de código via Claude Code, analisando diffs de PRs, mudanças de configuração e arquivos de código para identificar vulnerabilidades antes do merge.

## Categoria

DevSecOps / Code Review

## Nível

Intermediário

## Quando Usar

- Em revisão de PRs com impacto em segurança
- Antes de fazer merge de código que toca: autenticação, autorização, criptografia, entrada de dados, APIs externas, configurações de infra

## Procedimento Seguro

### O Que Revisar em um Diff de Segurança

```markdown
## Checklist de Security Review

### Autenticação e Autorização
- [ ] Novos endpoints têm middleware de autenticação?
- [ ] Há verificação de autorização para cada operação?
- [ ] JWTs/tokens são validados corretamente?
- [ ] Permissões seguem princípio de menor privilégio?

### Validação de Entrada
- [ ] Todas as entradas externas são validadas?
- [ ] Parâmetros de banco de dados usam binding (não concatenação)?
- [ ] Arquivos uploadados têm validação de tipo por conteúdo?
- [ ] Path traversal prevenido em operações de arquivo?

### Dados Sensíveis
- [ ] Novos campos sensíveis são criptografados?
- [ ] Logs não expõem dados sensíveis?
- [ ] Secrets não hardcoded no código?
- [ ] Dados sensíveis não em URLs (query params)?

### Dependências
- [ ] Novas dependências têm licença compatível?
- [ ] Versões fixadas no lockfile?
- [ ] Sem dependências com CVEs conhecidos?

### Configuração e Infra
- [ ] Novas configurações de CORS são restritivas?
- [ ] Headers de segurança mantidos?
- [ ] Sem expor portas ou serviços desnecessários?
- [ ] Secrets em variáveis de ambiente ou cofre?
```

### Template de Relatório de Security Review

```markdown
## Security Review: PR #XXX — [título]

**Revisor:** [nome]
**Data:** [data]
**Resultado:** APROVADO | APROVADO_COM_RESSALVAS | REQUER_MUDANÇAS

### Findings

**[SEV: CRÍTICO/ALTO/MÉDIO/BAIXO/INFO]** — [arquivo:linha]
- **Problema:** [descrição]
- **Risco:** [o que pode acontecer]
- **Recomendação:** [como corrigir]
- **Referência:** [CWE/OWASP/CVE]

### Pontos Positivos
- [boas práticas observadas]

### Itens para Acompanhamento
- [itens que não bloqueiam mas devem ser tratados]
```

### Itens que SEMPRE Bloqueiam Merge

```
- Secrets hardcoded (senhas, API keys, tokens)
- SQL injection (concatenação de strings em queries)
- Autenticação ausente em endpoints protegidos
- Deserialização de input externo não confiável
- Criptografia inexistente em dados sensíveis em repouso
- Dependência com CVE crítico conhecido
```

## Status de Curadoria

- **Segurança:** APPROVED
- **Licença:** REWRITTEN_ORIGINAL (template próprio de code review)
- **Publicação:** OK_FOR_PUBLIC_REPO
