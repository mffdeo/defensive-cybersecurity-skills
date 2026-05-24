---
name: pci-compliance
description: "Checklist e guia de implementação para conformidade com PCI DSS v4.0: proteção de dados de cartão, controles técnicos e preparação para auditoria"
category: compliance
level: avançado
license: CC-BY-4.0
version: 1.0
audit_status: APPROVED
---

# PCI DSS Compliance

## Objetivo

Orientar equipes técnicas na implementação de controles de segurança para conformidade com PCI DSS v4.0, cobrindo os 12 requisitos principais com foco nos controles técnicos mais críticos para proteção de dados de titulares de cartão (CHD).

## Categoria

Compliance / Segurança de Pagamentos

## Nível

Avançado

## Quando Usar

- Ao preparar sistemas que processam, armazenam ou transmitem dados de cartão
- Ao revisar postura de compliance de ambiente de pagamentos existente
- Antes de auditoria QSA (Qualified Security Assessor)
- Ao responder a achados de auditoria PCI

## Quando NÃO Usar

- Como substituto da consultoria de um QSA certificado para ambientes de alto volume
- Para ambientes fora do escopo PCI (não processam CHD)

## Pré-requisitos

- Diagrama de rede do CDE (Cardholder Data Environment)
- Inventário de sistemas que processam CHD
- QSA engajado para ambientes de nível 1 (>6M transações/ano)

## Checklist por Requisito PCI DSS v4.0

### Req 1 — Configuração de Firewall e Roteadores

```
- [ ] Regras documentadas e revisadas semestralmente
- [ ] Tráfego de entrada e saída do CDE restrito (default deny)
- [ ] DMZ configurada entre internet e CDE
- [ ] Segmentação de rede comprovada entre CDE e sistemas fora de escopo
- [ ] Componentes sem fio isolados do CDE
```

### Req 2 — Não Usar Padrões Fornecidos pelo Fornecedor

```
- [ ] Senhas padrão alteradas em TODOS os dispositivos
- [ ] Contas padrão removidas ou desabilitadas
- [ ] Funções desnecessárias desabilitadas (serviços, protocolos, portas)
- [ ] Inventário de sistemas e responsáveis atualizado
```

### Req 3 — Proteção de CHD Armazenado

```
- [ ] Política de retenção de dados: PAN não armazenado se não necessário
- [ ] PAN mascarado nas exibições (mostrar apenas últimos 4 dígitos)
- [ ] PAN criptografado em repouso (AES-256, TDES)
- [ ] Dados de autenticação sensíveis (CVV, PIN) NÃO armazenados após autorização
- [ ] Chaves de criptografia gerenciadas com HSM ou KMS
```

### Req 4 — Criptografia em Transmissão

```
- [ ] TLS 1.2+ em TODAS as transmissões de CHD
- [ ] TLS 1.0 e 1.1 desabilitados
- [ ] SSL desabilitado
- [ ] Certificados válidos, não auto-assinados em produção
- [ ] Strong cipher suites (sem RC4, DES, 3DES < 112-bit)
```

### Req 6 — Desenvolver e Manter Sistemas Seguros

```
- [ ] Processo de gerenciamento de vulnerabilidades e patches
- [ ] Patches críticos aplicados em até 1 mês
- [ ] Revisão de código seguro (SAST, DAST) em aplicações PCI
- [ ] WAF implementado na frente de aplicações web que processam CHD
- [ ] Treinamento de desenvolvimento seguro para devs
```

### Req 7 — Controle de Acesso

```
- [ ] Acesso a CHD somente por necessidade de negócio
- [ ] RBAC implementado e documentado
- [ ] Revisão periódica de acessos (trimestral para privilegiados)
```

### Req 8 — Gerenciamento de Identidade

```
- [ ] MFA obrigatório para acesso remoto e para acessar CDE
- [ ] IDs únicos por usuário (sem IDs compartilhados)
- [ ] Política de senha: mínimo 12 caracteres, complexidade, histórico de 4
- [ ] Contas inativas desabilitadas após 90 dias
- [ ] Sessões travadas após 15 minutos de inatividade
```

### Req 10 — Logging e Monitoramento

```
- [ ] Logs de todos os acessos a CHD
- [ ] Logs de eventos de segurança (login, falha, alteração de conta)
- [ ] Sincronização NTP em todos os sistemas do CDE
- [ ] Retenção de logs: 12 meses (3 meses online)
- [ ] IDS/IPS implementado no perímetro do CDE
```

### Req 11 — Testes de Segurança

```
- [ ] Varredura de vulnerabilidades interna (trimestral, após mudanças)
- [ ] Varredura externa por ASV aprovado (trimestral)
- [ ] Pentest anual por testador qualificado (e após mudanças significativas)
- [ ] Segmentação de rede testada anualmente
- [ ] Detecção de rogue wireless APs (trimestral)
```

### Req 12 — Política de Segurança

```
- [ ] Política de segurança da informação publicada e revisada anualmente
- [ ] Programa de conscientização de segurança (treinamento anual)
- [ ] Programa de resposta a incidentes documentado e testado
- [ ] Contratos com fornecedores incluem obrigações PCI
```

## Status de Curadoria

- **Segurança:** APPROVED
- **Licença:** REWRITTEN_ORIGINAL (baseado em PCI DSS v4.0 de domínio público)
- **Publicação:** OK_FOR_PUBLIC_REPO

## Observações

Referências: PCI DSS v4.0 (PCI Security Standards Council), OWASP PCI DSS Cheat Sheet, NIST SP 800-115.
