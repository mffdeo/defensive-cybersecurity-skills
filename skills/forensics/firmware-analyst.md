---
name: firmware-analyst
description: "Análise de firmware IoT/embarcado com binwalk e Ghidra: extração de sistemas de arquivos, identificação de credenciais hardcoded e busca por vulnerabilidades"
category: forensics
level: avançado
license: CC-BY-4.0
version: 1.0
audit_status: APPROVED_WITH_NOTES
---

# Firmware Analyst

## Objetivo

Analisar firmware de dispositivos IoT e embarcados para identificar vulnerabilidades: credenciais hardcoded, serviços inseguros, arquivos de configuração sensíveis e código vulnerável.

## Categoria

Forensics / IoT Security

## Nível

Avançado

## Quando Usar

- Pesquisa de segurança em firmware próprio ou de dispositivos que você possui
- Auditoria de segurança de dispositivos IoT em ambiente corporativo próprio
- CTF challenges
- Bug bounty com escopo explícito para análise de firmware

## Quando NÃO Usar

- Em dispositivos de terceiros sem autorização explícita
- Para extrair propriedade intelectual de concorrentes

> **Aviso:** Análise de firmware deve ser realizada apenas em firmware de sua propriedade ou com autorização explícita do fabricante. Respeite as leis de segurança computacional e direitos de propriedade intelectual.

## Pré-requisitos

- binwalk instalado (`pip install binwalk`)
- Ghidra (para análise de código)
- VM Linux isolada

## Procedimento Seguro

### Passo 1 — Identificação do Firmware

```bash
# Identificar tipo e arquitetura
file firmware.bin
binwalk firmware.bin  # identificar componentes

# Verificar entropia (alta = compressão/criptografia)
binwalk -E firmware.bin

# Verificar magic bytes de sistemas de arquivos
binwalk -B firmware.bin
```

### Passo 2 — Extração

```bash
# Extração automática de componentes
binwalk -e firmware.bin  # cria diretório _firmware.bin.extracted/

# Extração recursiva
binwalk -re firmware.bin

# Listar o que foi extraído
ls -la _firmware.bin.extracted/
```

### Passo 3 — Análise do Sistema de Arquivos

```bash
cd _firmware.bin.extracted/

# Verificar credenciais hardcoded
grep -r "password" . --include="*.conf" --include="*.sh" --include="*.txt" -i
grep -r "passwd" /etc/passwd* 2>/dev/null
grep -r "admin" . -i | grep -v ".png\|.jpg"

# Verificar chaves privadas e certificados
find . -name "*.pem" -o -name "*.key" -o -name "*.crt" 2>/dev/null
grep -r "BEGIN RSA PRIVATE KEY\|BEGIN PRIVATE KEY" . -r

# Scripts de inicialização
find . -name "init.d" -o -name "rc.d" -o -name "inittab" | xargs ls -la 2>/dev/null

# Binários SUID (potencial escalada de privilégio)
find . -perm -4000 2>/dev/null
```

### Passo 4 — Análise de Serviços e Portas

```bash
# Identificar serviços habilitados
grep -r "telnetd\|dropbear\|httpd\|ftpd" . -r -i

# Verificar scripts de inicialização para serviços inseguros
cat ./etc/rc.local 2>/dev/null
ls ./etc/init.d/ 2>/dev/null
```

### Passo 5 — Análise de Binários com Ghidra

```bash
# Identificar arquitetura para configurar Ghidra corretamente
file ./bin/busybox  # ou outro binário principal
# Output: ELF 32-bit LSB, ARM, EABI5 — configurar Ghidra para ARM

# Em Ghidra:
# 1. Importar binário
# 2. Configurar linguagem/arquitetura correta
# 3. Analisar
# 4. Buscar funções de autenticação: strcmp, strcasecmp, strncmp
# 5. Analisar fluxo de verificação de senha
```

## Checklist de Segurança

- [ ] Firmware analisado é de dispositivo próprio ou autorizado
- [ ] Ambiente isolado (sem execução de binários não confiáveis no host)
- [ ] Credenciais hardcoded documentadas como vulnerabilidades
- [ ] Relatório de findings para equipe de segurança

## Status de Curadoria

- **Segurança:** APPROVED_WITH_NOTES (somente em firmware próprio/autorizado; ambiente isolado)
- **Licença:** REWRITTEN_ORIGINAL (baseado em binwalk docs e IoT security research techniques)
- **Publicação:** OK_FOR_PUBLIC_REPO
