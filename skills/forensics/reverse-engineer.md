---
name: reverse-engineer
description: "Engenharia reversa defensiva com Ghidra e radare2: análise de código compilado, reconstrução de lógica de negócio e identificação de vulnerabilidades em software próprio"
category: forensics
level: avançado
license: CC-BY-4.0
version: 1.0
audit_status: APPROVED_WITH_NOTES
---

# Reverse Engineer

## Objetivo

Aplicar técnicas de engenharia reversa defensivamente para analisar código compilado, identificar vulnerabilidades, entender comportamento de malware e reconstruir lógica de software. Cobre Ghidra, radare2 e análise de assembly.

## Categoria

Forensics / Security Research

## Nível

Avançado

## Quando Usar

- Análise de malware em laboratório isolado
- Pesquisa de vulnerabilidades em software próprio
- CTF (Capture The Flag) challenges
- Verificação de integridade de software antes de uso

## Quando NÃO Usar

- Para engenharia reversa de software proprietário de terceiros sem autorização (violação de EULA/copyright)
- Para contornar proteções de DRM/licença

> **Aviso legal:** Engenharia reversa de software é regulamentada por lei. No Brasil, a Lei 9.609/98 (Lei de Software) e o Código Penal podem se aplicar. Verifique as legalidade antes de analisar software de terceiros. Contextos legítimos: pesquisa de segurança autorizada, interoperabilidade, análise de malware, CTF.

## Pré-requisitos

- Ghidra (gratuito, NSA) ou IDA Pro (comercial)
- radare2 (open source)
- VM isolada para análise de malware
- Conhecimento de arquiteturas x86/x64/ARM

## Procedimento Seguro

### Passo 1 — Workflow Ghidra

```
1. File → New Project → Import File
2. Auto-analyze: yes (demorado mas essencial)
3. Code Browser → Functions (F7)
4. Procurar main/WinMain ou entry point
5. Renomear funções ao analisar (melhora legibilidade)
6. Usar Comments (';') para anotações
7. Data Type Manager para estruturas customizadas
8. Script Manager: scripts Python/Java para automação

Dicas de eficiência:
- G: ir para endereço
- Ctrl+F: buscar em código
- Ctrl+Shift+F: buscar em todas as funções
- X: referências cruzadas (cross-references)
- L: renomear símbolo
```

### Passo 2 — Identificar Padrões Comuns

```
Verificação de senha típica:
- strcmp, strncmp, memcmp com retorno testado
- Procurar fluxo: entrada → transformação → comparação

Criptografia:
- Constantes conhecidas: AES S-box (0x63,0x7c,0x77...)
- xorpdq, aesenc, aesdec (AES-NI)
- Loops com XOR → cifra de stream simples

Network callbacks:
- WSAStartup, socket, connect (Windows)
- socket, connect, recv (Linux)
- getenv, strchr (parsing de ambiente)

Anti-analysis:
- RDTSC para timing detection
- IsDebuggerPresent (Windows)
- /proc/self/status parsing (Linux)
```

### Passo 3 — Análise de Funções com radare2

```bash
r2 -AA binary
[0x00000000]> s main     # ir para main
[0x00000000]> pdf        # disassembly de main
[0x00000000]> pdc        # pseudocódigo C (aproximado)
[0x00000000]> afn        # renomear função atual
[0x00000000]> axt @@ fcn.*  # referências para todas as funções

# Buscar strings hardcoded suspeitas
[0x00000000]> iz         # strings em data section
[0x00000000]> izz        # strings em todo o binário
[0x00000000]> / password  # busca por string
```

### Passo 4 — Documentação da Análise

```markdown
# Análise de Binary: [hash]

## Informações Básicas
- Tipo: PE32+ / ELF x64
- Compilador detectado: GCC 9.x / MSVC 2019
- Proteções: PIE, Stack Canary, NX

## Funções Identificadas
| Endereço | Nome Original | Nome Inferido | Função |
|---------|--------------|---------------|--------|
| 0x401000 | sub_401000 | check_license | Verificação de licença |
| 0x402500 | sub_402500 | decrypt_config | Descriptografar config |

## IOCs (se malware)
- Strings suspeitas: [lista]
- IPs/domínios: [lista]
- Chaves de registro: [lista]
```

## Checklist de Segurança

- [ ] Análise em VM isolada para binários suspeitos
- [ ] Autorização verificada para software de terceiros
- [ ] IOCs documentados e não acessados diretamente
- [ ] Legalidade verificada (EULA, lei local)

## Status de Curadoria

- **Segurança:** APPROVED_WITH_NOTES (contexto legal verificado; software próprio/malware isolado/CTF)
- **Licença:** REWRITTEN_ORIGINAL (técnicas de RE de domínio público)
- **Publicação:** OK_FOR_PUBLIC_REPO
