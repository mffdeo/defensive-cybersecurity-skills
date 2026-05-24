# OWASP Top 10 Web Application Security Review

## Objetivo

Orientar uma revisão defensiva de aplicações web com base na OWASP Top 10, ajudando desenvolvedores, revisores e agentes de IA a identificar riscos de segurança em requisitos, arquitetura, código, configuração, dependências, autenticação, logs e tratamento de erros.

## Categoria

AppSec / Secure Coding / Web Application Security

## Nível

Intermediário

## Quando usar

Use esta skill quando precisar:

- revisar uma aplicação web antes de publicar;
- revisar uma feature nova;
- avaliar requisitos de segurança;
- orientar um code review seguro;
- preparar um checklist de AppSec;
- revisar APIs, autenticação, autorização, logs, dependências e configurações;
- transformar a OWASP Top 10 em perguntas práticas para desenvolvimento.

## Quando não usar

Não use esta skill para:

- atacar aplicações de terceiros;
- explorar vulnerabilidades em sistemas reais sem autorização;
- criar payloads ofensivos;
- burlar controles de segurança;
- automatizar exploração;
- substituir uma auditoria profissional completa em sistemas críticos.

## Pré-requisitos

- Acesso autorizado ao projeto ou ambiente.
- Entendimento básico da arquitetura da aplicação.
- Conhecimento sobre autenticação, autorização, logs, dependências e ciclo de desenvolvimento.
- Permissão para revisar código, configuração ou documentação do sistema.

## Entrada esperada

Forneça, quando disponível:

- descrição da aplicação;
- stack usada;
- principais fluxos de usuário;
- modelo de autenticação;
- papéis e permissões;
- endpoints ou módulos principais;
- integrações externas;
- dependências críticas;
- pipeline de deploy;
- política de logs e monitoramento;
- tratamento de erros;
- requisitos de segurança conhecidos.

## Saída esperada

A skill deve produzir:

- checklist de riscos por categoria OWASP;
- perguntas de revisão;
- achados classificados por severidade;
- recomendações defensivas;
- itens que exigem revisão humana;
- plano de mitigação priorizado;
- evidências a coletar.

## Procedimento seguro

### 1. Definir escopo

Antes de revisar, identifique:

- qual aplicação será avaliada;
- quais módulos estão dentro do escopo;
- quais ambientes podem ser analisados;
- quais dados são sensíveis;
- quem é responsável pela aprovação;
- quais ações são somente leitura.

Não realize testes ativos sem autorização explícita.

### 2. Revisar A01:2025 — Broken Access Control

Verifique defensivamente:

- se cada rota sensível exige autenticação;
- se cada ação valida autorização no servidor;
- se usuários comuns não conseguem acessar dados de outros usuários;
- se há separação clara entre papéis;
- se endpoints administrativos são protegidos;
- se IDs previsíveis não permitem acesso indevido;
- se a aplicação valida permissão em cada requisição relevante.

Perguntas úteis:

- O controle de acesso está no backend ou apenas no frontend?
- Existem testes cobrindo usuário comum, admin e usuário sem sessão?
- Há risco de IDOR (Insecure Direct Object Reference)?
- Há endpoints esquecidos fora do middleware de autorização?

Saída recomendada:

- lista de rotas críticas;
- matriz papel x permissão;
- falhas de autorização encontradas;
- recomendações de correção.

### 3. Revisar A02:2025 — Security Misconfiguration

Verifique defensivamente:

- configurações de produção versus desenvolvimento;
- headers de segurança (CSP, HSTS, X-Frame-Options, X-Content-Type-Options);
- mensagens de erro expostas ao usuário;
- permissões abertas demais em serviços;
- serviços e funcionalidades desnecessários ativos;
- modo debug ativo em produção;
- CORS permissivo além do necessário;
- variáveis de ambiente expostas indevidamente;
- buckets, bancos ou painéis acessíveis sem controle adequado.

Perguntas úteis:

- O ambiente de produção está com debug desativado?
- Erros internos ou stack traces aparecem para o usuário final?
- Há configurações padrão de frameworks ou serviços não alteradas?
- CORS permite origens amplas sem necessidade de negócio?

### 4. Revisar A03:2025 — Software Supply Chain Failures

Verifique defensivamente:

- dependências desatualizadas ou com vulnerabilidades conhecidas;
- pacotes abandonados ou sem manutenção ativa;
- presença e integridade de lockfiles (package-lock.json, poetry.lock, etc.);
- origem e confiabilidade dos pacotes utilizados;
- plugins e extensões de terceiros;
- imagens de container e sua origem;
- ações de CI/CD de terceiros e se estão pinadas por hash ou versão;
- processos de revisão antes de atualizar dependências críticas.

Perguntas úteis:

- Existe processo de atualização e triagem de dependências?
- O pipeline usa ações de terceiros pinadas por versão ou hash?
- Há revisão humana antes de atualizar pacotes críticos?
- Dependências são escaneadas regularmente por vulnerabilidades?

### 5. Revisar A04:2025 — Cryptographic Failures

Verifique defensivamente:

- uso obrigatório de HTTPS em todos os endpoints;
- armazenamento de senhas com algoritmo adequado para senhas (bcrypt, Argon2, scrypt);
- proteção e opacidade de tokens e segredos;
- rotação de chaves e segredos;
- segredos fora do código-fonte e do controle de versão;
- dados sensíveis em repouso com proteção adequada;
- dados sensíveis em trânsito com criptografia moderna;
- algoritmos fracos ou obsoletos (MD5, SHA-1, DES, RC4).

Perguntas úteis:

- Senhas são armazenadas com algoritmo projetado para senhas?
- Tokens são protegidos contra exposição acidental em logs ou respostas?
- Chaves e segredos estão em cofre de segredos ou variáveis seguras (não em código)?
- Dados sensíveis aparecem em logs, respostas de erro ou headers desnecessários?

### 6. Revisar A05:2025 — Injection

Verifique defensivamente:

- uso de queries SQL parametrizadas ou prepared statements;
- validação e sanitização de entrada no servidor;
- escaping adequado na saída;
- uso seguro de ORM (sem interpolação direta);
- invocação de comandos de sistema;
- templates de servidor com escape automático;
- consultas NoSQL;
- filtros LDAP, XPath ou similares.

Perguntas úteis:

- Dados fornecidos pelo usuário chegam diretamente a interpretadores?
- Existem concatenações de strings em queries ou comandos?
- Há validação de entrada no servidor (não apenas no cliente)?
- O ORM está sendo usado de forma segura, sem raw queries desnecessárias?

Não inclua payloads ofensivos. Foque em identificar padrões de código inseguros e recomendar padrões seguros.

### 7. Revisar A06:2025 — Insecure Design

Verifique defensivamente:

- se ameaças foram consideradas na fase de design (threat modeling);
- se fluxos legítimos podem ser abusados além do esperado;
- se há requisitos de segurança documentados;
- se limites de taxa (rate limiting) estão aplicados onde necessário;
- se há segregação de responsabilidades em operações sensíveis;
- se fluxos críticos têm etapas de aprovação ou confirmação;
- se a aplicação é segura por padrão (secure by default);
- se há falhas estruturais que não seriam resolvidas apenas com patch de código.

Perguntas úteis:

- O sistema tem threat model documentado?
- Existem fluxos de negócio que podem ser abusados (compra sem pagamento, acesso sem autenticação)?
- Há rate limiting aplicado em endpoints sensíveis (login, reset de senha, APIs)?
- Regras de negócio críticas são validadas no servidor?

### 8. Revisar A07:2025 — Authentication Failures

Verifique defensivamente:

- política de senha com requisitos mínimos adequados;
- suporte a MFA onde aplicável;
- proteção e configuração segura de sessão;
- expiração de tokens e sessões;
- fluxo de recuperação de senha sem bypass de autenticação;
- proteção contra tentativas massivas (brute force, credential stuffing);
- cookies com flags de segurança (Secure, HttpOnly, SameSite);
- logout efetivo com invalidação de sessão no servidor.

Perguntas úteis:

- Sessões expiram adequadamente por inatividade e tempo absoluto?
- Cookies de sessão usam flags Secure, HttpOnly e SameSite?
- O fluxo de reset de senha exige verificação adequada de identidade?
- Há proteção contra automação abusiva em endpoints de autenticação?

### 9. Revisar A08:2025 — Software or Data Integrity Failures

Verifique defensivamente:

- integridade de dados críticos e proteção contra alteração indevida;
- processo de atualização de software com verificação de origem;
- segurança do pipeline CI/CD contra alterações não autorizadas;
- integridade dos artefatos de build;
- plugins e extensões com verificação de integridade;
- processamento seguro de dados serializados;
- validação da origem de dados e eventos recebidos;
- proteção de webhooks e integrações contra falsificação.

**Nota sobre desserialização:** Insecure Deserialization apareceu como categoria explícita em versões anteriores da OWASP Top 10 (A08:2017). Neste framework deve ser considerada como risco relacionado ao processamento inseguro de dados ou objetos recebidos de fontes não confiáveis. A recomendação defensiva é: evitar desserializar dados não confiáveis, validar formato e tipo antes de processar, limitar os tipos aceitos durante desserialização, preferir formatos simples e sem execução de código (JSON sobre formatos binários complexos) e aplicar integridade criptográfica quando necessário.

Perguntas úteis:

- Dados recebidos via webhook têm sua origem verificada (assinatura, HMAC)?
- O pipeline CI/CD tem controles contra injeção de código malicioso?
- Atualizações automáticas verificam integridade e autenticidade antes de aplicar?
- Dados serializados recebidos de fontes externas são validados antes de processar?

### 10. Revisar A09:2025 — Security Logging and Alerting Failures

Verifique defensivamente:

- logs de eventos de autenticação (sucesso e falha);
- logs de autorização negada;
- registro de eventos administrativos e alterações críticas;
- registro de falhas de validação relevantes;
- erros e exceções críticas registrados;
- alertas para comportamento suspeito;
- política de retenção de logs;
- proteção contra vazamento de dados sensíveis nos próprios logs.

Perguntas úteis:

- Tentativas de login suspeitas ou repetidas são registradas?
- Acesso negado a recursos protegidos é registrado?
- Alterações administrativas críticas geram trilha de auditoria?
- Logs são monitorados ativamente ou apenas armazenados?

### 11. Revisar A10:2025 — Mishandling of Exceptional Conditions

Verifique defensivamente:

- tratamento adequado de todas as exceções previstas e imprevistas;
- mensagens de erro ao usuário sem detalhes internos;
- ausência de falhas silenciosas em operações críticas;
- ausência de exposição de stack trace ou informações de debug;
- comportamento consistente e seguro em cenários de falha;
- fallback para estado seguro (fail secure, não fail open);
- ausência de condições que levem à negação de serviço por erros não tratados.

Perguntas úteis:

- A aplicação expõe detalhes internos, caminhos de arquivo ou stack traces em erros?
- Exceções críticas são registradas para análise posterior?
- Falhas levam o sistema para um estado seguro (acesso negado) ou inseguro (acesso permitido)?
- Erros em integrações externas são tratados e não causam comportamento inesperado?

## Checklist de segurança

- [ ] O escopo da revisão está autorizado e documentado.
- [ ] A revisão é somente defensiva.
- [ ] Nenhum payload ofensivo será criado.
- [ ] Nenhum teste ativo será feito sem permissão explícita.
- [ ] A01 — Controle de acesso foi revisado.
- [ ] A02 — Configuração de segurança foi revisada.
- [ ] A03 — Dependências e supply chain foram revisadas.
- [ ] A04 — Criptografia e proteção de dados foram revisadas.
- [ ] A05 — Pontos de injeção foram revisados por padrão de código seguro.
- [ ] A06 — Design e ameaças foram revisados.
- [ ] A07 — Autenticação e sessão foram revisadas.
- [ ] A08 — Integridade de software e dados foi revisada.
- [ ] A09 — Logs, alertas e monitoramento foram revisados.
- [ ] A10 — Tratamento de exceções foi revisado.
- [ ] Achados foram priorizados por risco.
- [ ] Recomendações foram documentadas.

## Exemplo seguro e controlado

**Entrada:**

```text
Aplicação: portal interno de chamados
Stack: backend Python/FastAPI, frontend React, banco PostgreSQL
Autenticação: login com JWT
Papéis: usuário, atendente, administrador
Objetivo: revisar segurança antes de publicar MVP
```

**Saída esperada resumida:**

```text
# Revisão OWASP Top 10 — Portal de Chamados

## Achados críticos

- Controle de acesso: confirmar se usuários comuns não acessam chamados de outros usuários.
- Autenticação: revisar expiração e rotação de tokens JWT.
- Logs: adicionar trilha para alterações administrativas.

## Achados médios

- Dependências: configurar revisão periódica de pacotes.
- Configuração: revisar CORS e headers de segurança.

## Próximas ações

1. Criar matriz papel x permissão.
2. Adicionar testes de autorização por papel.
3. Revisar armazenamento de segredos.
4. Configurar logs de eventos sensíveis.
5. Validar tratamento de erros em todos os endpoints.
```

## Formato de relatório recomendado

```markdown
# Relatório de Revisão OWASP Top 10

## Escopo

## Resumo executivo

## Achados por categoria

| Categoria OWASP | Severidade | Achado | Evidência | Recomendação | Responsável |
|---|---|---|---|---|---|

## Riscos críticos

## Riscos médios

## Riscos baixos

## Itens sem evidência suficiente

## Recomendações prioritárias

## Próximos passos
```

## Limitações

Esta skill não substitui:

- pentest profissional;
- revisão manual especializada;
- threat modeling completo;
- auditoria formal de conformidade;
- testes automatizados de segurança;
- validação jurídica ou regulatória.

Ela é um guia defensivo para estruturar revisões de segurança em aplicações web.

## Status de curadoria

- Segurança: APPROVED
- Licença: REWRITTEN_ORIGINAL
- Publicação: OK_FOR_PUBLIC_REPO
- Referência conceitual: OWASP Top 10

## Observações

A skill deve ser usada para defesa, educação, revisão de requisitos, revisão de arquitetura e melhoria de aplicações web. Qualquer teste ativo deve ocorrer somente em ambiente próprio, laboratório ou sistema com autorização formal.
