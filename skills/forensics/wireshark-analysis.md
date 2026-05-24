---
name: wireshark-analysis
description: "Análise forense de tráfego de rede com Wireshark e tshark: identificação de comunicações suspeitas, extração de IOCs e análise de protocolos em capturas locais"
category: forensics
level: intermediário
license: CC-BY-4.0
version: 1.0
audit_status: APPROVED
---

# Wireshark Analysis

## Objetivo

Analisar capturas de tráfego de rede (PCAP) para identificar comunicações suspeitas, exfiltração de dados, malware C2 e anomalias de protocolo. Trabalha sobre capturas pré-coletadas ou da própria rede.

## Categoria

Forense Digital / Network Security

## Nível

Intermediário

## Quando Usar

- Análise de tráfego capturado durante incidente
- Verificar comunicações suspeitas em segmento de rede próprio
- Análise de malware (comunicações C2)
- Troubleshooting de segurança de rede

## Quando NÃO Usar

- Para capturar tráfego de redes de terceiros sem autorização
- Em ambientes onde a captura viola política de privacidade sem base legal

## Pré-requisitos

- Arquivo PCAP pré-coletado ou permissão para capturar na rede própria
- Wireshark ou tshark instalado
- Conhecimento básico de TCP/IP

## Procedimento Seguro

### Passo 1 — Visão Geral da Captura

```bash
# Estatísticas gerais com tshark
tshark -r capture.pcap -q -z io,stat,0
tshark -r capture.pcap -q -z conv,ip

# Top conversações por volume
tshark -r capture.pcap -q -z conv,tcp | head -20

# Protocolos presentes
tshark -r capture.pcap -q -z phs  # protocol hierarchy statistics
```

### Passo 2 — Identificar Hosts e Conexões

```bash
# Extrair todos os IPs únicos
tshark -r capture.pcap -T fields -e ip.src | sort -u
tshark -r capture.pcap -T fields -e ip.dst | sort -u

# DNS queries (identificar domínios consultados)
tshark -r capture.pcap -Y "dns.flags.response == 0" \
    -T fields -e dns.qry.name | sort -u

# Conexões TCP estabelecidas
tshark -r capture.pcap -Y "tcp.flags.syn==1 && tcp.flags.ack==0" \
    -T fields -e ip.src -e ip.dst -e tcp.dstport | sort -u
```

### Passo 3 — Identificar Tráfego Suspeito

```bash
# HTTP requests (potencial exfiltração ou C2)
tshark -r capture.pcap -Y "http.request" \
    -T fields -e ip.dst -e http.host -e http.request.uri

# Downloads de executáveis
tshark -r capture.pcap -Y 'http.response && (http.file_data contains "MZ")' \
    -T fields -e ip.src -e http.content_type

# Beaconing (conexões regulares — possível C2)
tshark -r capture.pcap -Y "tcp.flags.syn==1 && tcp.flags.ack==0" \
    -T fields -e frame.time_epoch -e ip.dst -e tcp.dstport | \
    awk '{print $2, $3}' | sort | uniq -c | sort -rn | head -20

# Tráfego para portas incomuns
tshark -r capture.pcap -Y "tcp.dstport > 1024 && !(tcp.dstport == 8080) && !(tcp.dstport == 8443)" \
    -T fields -e ip.dst -e tcp.dstport | sort | uniq -c | sort -rn
```

### Passo 4 — Extrair Artefatos

```bash
# Extrair objetos HTTP (arquivos transferidos)
tshark -r capture.pcap --export-objects http,./http_objects

# Extrair credenciais HTTP Basic (plaintext)
tshark -r capture.pcap -Y "http.authorization" \
    -T fields -e http.authorization

# Extrair certificados TLS (para análise de CN e issuer)
tshark -r capture.pcap -Y "ssl.handshake.certificate" \
    -T fields -e x509ce.subjectAltName -e x509sat.uTF8String
```

### Passo 5 — Filtros Wireshark Úteis

```
# Filtros de display para análise manual:

# Tráfego de host específico
ip.addr == 192.168.1.100

# DNS para domínios suspeitos (substituir pelo padrão)
dns.qry.name contains "suspicious"

# Conexões TLS sem SNI legítimo (possível malware)
ssl.handshake.type == 1 && !(ssl.handshake.extensions_server_name)

# ICMP tunneling (payload grande)
icmp && data.len > 100

# Beaconing — intervalos regulares
frame.time_delta_displayed < 0.001 || frame.time_delta_displayed > 59
```

## Checklist de Segurança

- [ ] Arquivo PCAP tratado como evidência (hash calculado)
- [ ] Análise em ambiente isolado
- [ ] IPs/domínios suspeitos verificados em threat intel sem acessar diretamente
- [ ] IOCs extraídos e documentados
- [ ] Análise temporizada (qual tráfego ocorreu quando)

## Status de Curadoria

- **Segurança:** APPROVED
- **Licença:** REWRITTEN_ORIGINAL (baseado em documentação Wireshark — GPL)
- **Publicação:** OK_FOR_PUBLIC_REPO

## Observações

Referências: Wireshark User Guide, tshark man page, SANS Network Forensics.
