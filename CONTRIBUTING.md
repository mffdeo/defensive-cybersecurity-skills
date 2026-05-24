# Como Contribuir

## Princípios Fundamentais

Toda contribuição deve ser:

1. **Defensiva** — foco em proteção, detecção, prevenção e resposta
2. **Educativa** — clara, bem documentada, com exemplos controlados
3. **Ética** — sem código ofensivo funcional, sem uso contra terceiros sem autorização
4. **Original** — conteúdo próprio ou com licença compatível explícita

## O Que Aceitamos

- Skills de hardening e configuração segura
- Guias de threat modeling (STRIDE, PASTA, MITRE ATT&CK)
- Checklists de auditoria e compliance (OWASP, NIST, CIS)
- Playbooks de resposta a incidentes
- Guias de DevSecOps e SAST/DAST/SCA
- Guias de desenvolvimento seguro (secure coding)
- Skills de forense digital e análise de malware (apenas análise de amostras controladas)
- Guias de segurança em cloud (hardening, IAM, auditoria)

## O Que NÃO Aceitamos

- Exploits funcionais contra vulnerabilidades reais
- Payloads ofensivos (webshells, reverse shells, malware)
- Ferramentas de brute-force, enumeração agressiva ou DoS
- Técnicas de evasão de controles de segurança
- Conteúdo copiado sem licença explícita de redistribuição
- Skills sem aviso de uso responsável quando aplicável

## Formato de uma Skill

Cada skill deve seguir o template em `docs/modelo-de-skill.md` e incluir:

```
skills/<categoria>/<nome-da-skill>/
├── SKILL.md          ← arquivo principal (obrigatório)
├── resources/        ← playbooks, checklists (opcional)
└── assets/           ← templates, YAML, configs (opcional)
```

## Processo de Contribuição

1. Abra uma **issue** descrevendo a skill que deseja adicionar
2. Aguarde aprovação do mantenedor
3. Faça um fork e crie um branch: `feat/skill-nome-da-skill`
4. Crie a skill seguindo o template
5. Abra um Pull Request com:
   - Descrição da skill e sua utilidade defensiva
   - Categoria proposta
   - Declaração de autoria e licença do conteúdo
6. A skill passará por revisão de segurança antes de ser aceita

## Licença das Contribuições

Ao contribuir, você declara que:
- O conteúdo é de sua autoria ou possui licença compatível com CC BY 4.0 ou MIT
- Você autoriza a redistribuição sob a licença deste repositório
- O conteúdo não viola direitos de terceiros

## Código de Conduta

- Trate todos os colaboradores com respeito
- Não use este repositório para qualquer propósito ilegal ou antiético
- Qualquer comportamento abusivo resultará em banimento imediato
