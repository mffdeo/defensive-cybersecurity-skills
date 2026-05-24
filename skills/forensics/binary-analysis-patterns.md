---
name: binary-analysis-patterns
description: "Análise estática e dinâmica de binários com Ghidra, radare2 e strings: identificação de funções suspeitas, análise de imports/exports e decompilação de código"
category: forensics
level: avançado
license: CC-BY-4.0
version: 1.0
audit_status: APPROVED_WITH_NOTES
---

# Binary Analysis Patterns

## Objetivo

Analisar binários executáveis (PE, ELF, Mach-O) para identificar funcionalidades, comportamentos suspeitos e vulnerabilidades usando ferramentas de análise estática. Aplicável em forense, análise de malware e pesquisa de vulnerabilidades em software próprio.

## Categoria

Forensics / Reverse Engineering

## Nível

Avançado

## Quando Usar

- Análise de malware em ambiente isolado
- Pesquisa de vulnerabilidades em software próprio ou autorizado
- CTF e treinamentos de segurança
- Forense de incidentes

## Quando NÃO Usar

- Para analisar software proprietário de terceiros sem autorização (violação de EULA e leis de copyright)
- Para engenharia reversa com objetivo de violação de DRM

> **Aviso:** Análise de binários deve ser realizada apenas em software de sua propriedade, software open source, amostras de malware em ambiente isolado, ou no contexto de CTF/pesquisa autorizada. Respeite leis de copyright e acordos de licença.

## Pré-requisitos

- VM isolada para análise de executáveis suspeitos
- Ghidra ou radare2 instalados
- binutils (objdump, strings, nm, readelf)

## Procedimento Seguro

### Passo 1 — Coleta de Informações Iniciais

```bash
# Identificar tipo de arquivo
file binary_sample

# Hash para referência e threat intel
sha256sum binary_sample

# Informações PE/ELF
readelf -h binary_sample  # ELF
objdump -f binary_sample  # geral

# Seções e permissões
readelf -S binary_sample  # ELF sections
objdump -h binary_sample
```

### Passo 2 — Strings e Artefatos

```bash
# Extrair strings legíveis
strings binary_sample
strings -n 8 binary_sample  # mínimo 8 chars

# Filtrar por padrões interessantes
strings binary_sample | grep -E "(http|ftp|cmd|exec|password|token|key|HKEY)"
strings binary_sample | grep -E "[0-9]{1,3}\.[0-9]{1,3}\.[0-9]{1,3}\.[0-9]{1,3}"

# Strings de Unicode (Wide)
strings -el binary_sample  # little-endian 16-bit
```

### Passo 3 — Análise de Imports/Exports

```bash
# Imports — o que o binário usa do sistema
# APIs suspeitas: CreateRemoteThread, VirtualAllocEx, WriteProcessMemory (injeção)
# RegCreateKeyEx (persistência), WinExec, ShellExecute (execução)
objdump -d --section=.plt binary_sample
nm -D binary_sample 2>/dev/null | grep " U "  # undefined (imports)

# readelf para ELF
readelf --syms binary_sample | grep FUNC
```

### Passo 4 — Ghidra (Decompilação)

```
# Ghidra — workflow básico
1. File → New Project → Import binary_sample
2. Analyze: yes (análise automática)
3. Symbol Tree → Functions: revisar funções
4. Identificar: main(), WinMain(), ou funções com nomes suspeitos
5. Decompiler window: visualizar código C decompilado
6. Search → Memory → buscar strings identificadas no passo 2
7. Code Browser: analisar referências a APIs suspeitas
```

### Passo 5 — radare2 (CLI)

```bash
# Análise básica
r2 binary_sample
[0x00000000]> aaa    # analisar tudo
[0x00000000]> afl    # listar funções
[0x00000000]> pdf @ main  # disassembly de main
[0x00000000]> iz    # strings
[0x00000000]> ii    # imports
[0x00000000]> iE    # exports
[0x00000000]> q
```

## Checklist de Segurança

- [ ] Hash calculado antes da análise
- [ ] Análise de binários suspeitos em VM isolada
- [ ] Não executar binários suspeitos no host
- [ ] Autorização verificada antes de analisar software de terceiros
- [ ] IOCs documentados

## Status de Curadoria

- **Segurança:** APPROVED_WITH_NOTES (análise em binários próprios/autorizados/malware isolado apenas)
- **Licença:** REWRITTEN_ORIGINAL (baseado em técnicas de análise de domínio público)
- **Publicação:** OK_FOR_PUBLIC_REPO
