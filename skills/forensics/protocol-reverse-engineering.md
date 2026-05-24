---
name: protocol-reverse-engineering
description: "Análise e engenharia reversa de protocolos de rede proprietários usando Wireshark, Scapy e análise de tráfego capturado para documentação de protocolos desconhecidos"
category: forensics
level: avançado
license: CC-BY-4.0
version: 1.0
audit_status: APPROVED_WITH_NOTES
---

# Protocol Reverse Engineering

## Objetivo

Analisar protocolos de rede proprietários ou desconhecidos usando capturas de tráfego para documentar o funcionamento, identificar vulnerabilidades e desenvolver dissectors. Aplicável em forense, IoT e pesquisa defensiva.

## Categoria

Forensics / Network Security

## Nível

Avançado

## Quando Usar

- Análise forense de comunicações de malware (C2 protocols)
- Pesquisa de segurança em dispositivos IoT próprios
- Documentação de protocolos legados sem documentação
- CTF challenges

## Quando NÃO Usar

- Para analisar tráfego de redes de terceiros sem autorização
- Para interceptar comunicações sem base legal (Lei 9.296/96 no Brasil)

> **Aviso:** Análise de protocolos deve ser realizada sobre tráfego de sua própria rede ou de capturas autorizadas. Interceptação não autorizada de comunicações é crime no Brasil.

## Pré-requisitos

- Capture de tráfego PCAP (da própria rede/lab)
- Wireshark, tshark, Scapy instalados
- Python 3.8+
- Conhecimento de TCP/IP e formatos binários

## Procedimento Seguro

### Passo 1 — Análise Inicial da Captura

```bash
# Identificar fluxos do protocolo desconhecido
tshark -r capture.pcap -q -z conv,tcp

# Filtrar por porta do protocolo
tshark -r capture.pcap -Y "tcp.port == 12345" -x | head -100

# Visualizar bytes em hex + ASCII
tshark -r capture.pcap -Y "tcp.port == 12345" \
    -T fields -e tcp.payload | head -20 | \
    while read line; do echo "$line" | xxd; done
```

### Passo 2 — Extração de Fluxos TCP

```python
from scapy.all import rdpcap, TCP, Raw

def extract_flows(pcap_file: str, port: int) -> dict:
    """Extrair fluxos TCP por par src:dst."""
    packets = rdpcap(pcap_file)
    flows = {}
    
    for pkt in packets:
        if TCP in pkt and Raw in pkt:
            if pkt[TCP].dport == port or pkt[TCP].sport == port:
                key = f"{pkt.src}:{pkt[TCP].sport}->{pkt.dst}:{pkt[TCP].dport}"
                if key not in flows:
                    flows[key] = b""
                flows[key] += bytes(pkt[Raw])
    
    return flows

flows = extract_flows("capture.pcap", 12345)
for flow_id, data in flows.items():
    print(f"\nFluxo: {flow_id}")
    print(f"Tamanho: {len(data)} bytes")
    print(f"Hex preview: {data[:32].hex()}")
    print(f"ASCII: {data[:32]}")
```

### Passo 3 — Identificar Estrutura do Protocolo

```python
def analyze_messages(data: bytes) -> list:
    """
    Tentar identificar mensagens no stream.
    Heurísticas: magic bytes, comprimento, delimitadores.
    """
    messages = []
    offset = 0
    
    while offset < len(data):
        # Verificar se há um campo de comprimento (comum em protocolos binários)
        if offset + 4 <= len(data):
            # Tentar interpretar primeiros 4 bytes como comprimento (big-endian)
            msg_len = int.from_bytes(data[offset:offset+4], byteorder='big')
            if 0 < msg_len < 65536 and offset + 4 + msg_len <= len(data):
                msg = data[offset+4:offset+4+msg_len]
                messages.append({
                    "offset": offset,
                    "length": msg_len,
                    "data": msg,
                    "hex": msg.hex(),
                    "printable": msg.decode('ascii', errors='replace')
                })
                offset += 4 + msg_len
                continue
        offset += 1
    
    return messages
```

### Passo 4 — Documentar o Protocolo

```markdown
# Protocolo XYZ — Análise e Documentação

## Header (4 bytes)
| Offset | Tamanho | Campo | Valores Observados |
|--------|---------|-------|-------------------|
| 0 | 2 | Magic | 0x4142 ("AB") |
| 2 | 1 | Tipo | 0x01=Auth, 0x02=Data, 0x03=ACK |
| 3 | 1 | Flags | Bit 0=Encrypted, Bit 1=Compressed |

## Payload (variável)
| Offset | Tamanho | Campo | Descrição |
|--------|---------|-------|-----------|
| 0 | 2 | Length | Comprimento do payload |
| 2 | N | Data | Dados da mensagem |
```

## Checklist de Segurança

- [ ] Análise sobre capturas autorizadas ou da própria rede
- [ ] Não executar código extraído do protocolo analisado
- [ ] Documentação de vulnerabilidades encontradas para o responsável
- [ ] Não publicar vulnerabilidades sem coordenação com fabricante

## Status de Curadoria

- **Segurança:** APPROVED_WITH_NOTES (análise em rede própria ou autorizada apenas)
- **Licença:** REWRITTEN_ORIGINAL (técnicas de análise de protocolos de domínio público)
- **Publicação:** OK_FOR_PUBLIC_REPO
