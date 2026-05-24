---
name: memory-forensics
description: "Guia defensivo de análise forense de memória RAM com Volatility 3: identificação de processos maliciosos, conexões suspeitas e artefatos de malware em dumps de memória"
category: forensics
level: avançado
license: CC-BY-4.0
version: 1.0
audit_status: APPROVED_WITH_NOTES
---

# Memory Forensics

## Objetivo

Analisar dumps de memória RAM para identificar indicadores de comprometimento (IOCs), processos maliciosos, conexões de rede suspeitas e artefatos de malware, seguindo procedimentos forenses com preservação de evidências.

## Categoria

Forense Digital / Incident Response

## Nível

Avançado

## Quando Usar

- Durante investigação de incidente de segurança (IR)
- Para análise post-mortem de sistema comprometido
- Em análise de malware em ambiente isolado
- Em exercícios CTF ou treinamentos de forense

## Quando NÃO Usar

- Em sistemas de produção em execução sem autorização formal
- Para capturar memória de sistemas de terceiros sem mandado/autorização

> **Aviso:** Dumps de memória podem conter dados extremamente sensíveis: senhas em texto claro, tokens, dados pessoais, informações de negócio confidenciais. Trate como evidência com cadeia de custódia.

## Pré-requisitos

- Dump de memória pré-coletado (não colete de sistemas não autorizados)
- Volatility 3 instalado
- Python 3.8+, mínimo 8GB RAM para análise
- Ambiente isolado sem conexão com internet

## Entrada Esperada

- Arquivo de dump de memória (.raw, .vmem, .dmp, .mem)
- Informações sobre o sistema: OS, arquitetura, data/hora do dump
- Contexto do incidente (o que foi observado antes do dump)

## Saída Esperada

- Lista de processos suspeitos com PIDs
- Conexões de rede ativas no momento do dump
- Artefatos de malware identificados (injeção de processo, hooks)
- IOCs para enriquecimento em threat intelligence

## Procedimento Seguro

### Passo 1 — Preparação e Verificação de Integridade

```bash
# Calcular e registrar hash ANTES da análise (chain of custody)
sha256sum memory.raw > memory.raw.sha256
md5sum memory.raw >> memory.raw.sha256

# Verificar hash após transferência
sha256sum -c memory.raw.sha256
```

### Passo 2 — Identificar o Perfil do Sistema

```bash
# Volatility 3 identifica automaticamente
python3 vol.py -f memory.raw windows.info
python3 vol.py -f memory.raw linux.info
```

### Passo 3 — Análise de Processos

```bash
# Listar processos (incluindo ocultos)
python3 vol.py -f memory.raw windows.pslist
python3 vol.py -f memory.raw windows.pstree

# Detectar processos com técnicas de evasão
python3 vol.py -f memory.raw windows.psscan    # scan direto na memória

# Comparar pslist vs psscan (diferença = processo oculto)
python3 vol.py -f memory.raw windows.cmdline  # linha de comando de cada processo
python3 vol.py -f memory.raw windows.dlllist   # DLLs carregadas por processo
```

### Passo 4 — Análise de Rede

```bash
# Conexões de rede no momento do dump
python3 vol.py -f memory.raw windows.netstat
python3 vol.py -f memory.raw windows.netscan

# Atenção: conexões em estado ESTABLISHED para IPs externos desconhecidos
```

### Passo 5 — Análise de Injeções e Hooks

```bash
# Detectar code injection (processos com páginas RWX)
python3 vol.py -f memory.raw windows.malfind

# Verificar hooks de API (SSDT hooks)
python3 vol.py -f memory.raw windows.ssdt

# Extrair módulos de kernel suspeitos
python3 vol.py -f memory.raw windows.modules
python3 vol.py -f memory.raw windows.modscan
```

### Passo 6 — Extração de Artefatos

```bash
# Extrair executável de processo suspeito (PID=1234)
python3 vol.py -f memory.raw windows.procdump --pid 1234

# Extrair DLL injetada de região de memória suspeita
python3 vol.py -f memory.raw windows.memmap --pid 1234
python3 vol.py -f memory.raw windows.dumpfiles --pid 1234

# Calcular hash dos executáveis extraídos para lookup em threat intel
sha256sum pid.1234.0x*.exe
```

## Checklist de Segurança

- [ ] Hash do dump calculado e registrado antes da análise
- [ ] Dump analisado em ambiente isolado (VM sem internet)
- [ ] Não acessar URLs/IPs encontrados no dump sem sandbox
- [ ] Dados sensíveis encontrados documentados e tratados conforme política
- [ ] Cadeia de custódia mantida se for evidência legal

## Status de Curadoria

- **Segurança:** APPROVED_WITH_NOTES (análise de dumps locais; não capturar memória de sistemas não autorizados)
- **Licença:** REWRITTEN_ORIGINAL (baseado em Volatility docs e The Art of Memory Forensics)
- **Publicação:** OK_FOR_PUBLIC_REPO

## Observações

Referências: Volatility 3 Documentation, "The Art of Memory Forensics" (Ligh, Case, et al.), SANS FOR508.
