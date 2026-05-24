---
name: security-scanning-security-hardening
description: "Hardening de sistemas Linux e aplicações com Lynis, CIS Benchmarks e automação de configurações seguras via Ansible"
category: devsecops
level: intermediário
license: CC-BY-4.0
version: 1.0
audit_status: APPROVED
---

# Security Hardening

## Objetivo

Reduzir a superfície de ataque de servidores Linux e aplicações aplicando CIS Benchmarks, executando auditorias com Lynis e automatizando configurações seguras com Ansible.

## Categoria

DevSecOps / Hardening

## Nível

Intermediário

## Quando Usar

- Ao configurar novos servidores de produção
- Em auditorias de segurança de infraestrutura
- Ao responder a achados de vulnerability scan

## Quando NÃO Usar

- Em servidores de terceiros sem autorização
- Sem testar em ambiente de staging antes de produção

## Procedimento Seguro

### Passo 1 — Auditoria com Lynis

```bash
# Instalar e executar auditoria
sudo apt install lynis
sudo lynis audit system

# Gerar relatório completo
sudo lynis audit system --report-file /tmp/lynis-report.txt

# Focar nos itens com "WARNING" e "SUGGESTION"
grep -E "WARNING|SUGGESTION" /tmp/lynis-report.txt
```

### Passo 2 — Hardening SSH

```bash
# /etc/ssh/sshd_config — configurações seguras
sudo cat >> /etc/ssh/sshd_config.d/security.conf << 'EOF'
Protocol 2
PermitRootLogin no
PasswordAuthentication no
PubkeyAuthentication yes
AuthorizedKeysFile .ssh/authorized_keys
MaxAuthTries 3
ClientAliveInterval 300
ClientAliveCountMax 2
LoginGraceTime 60
AllowUsers deploy devops
Banner /etc/ssh/banner
KexAlgorithms curve25519-sha256,curve25519-sha256@libssh.org
Ciphers chacha20-poly1305@openssh.com,aes256-gcm@openssh.com
MACs hmac-sha2-256-etm@openssh.com,hmac-sha2-512-etm@openssh.com
EOF

sudo sshd -t && sudo systemctl reload sshd
```

### Passo 3 — Firewall com UFW/nftables

```bash
# UFW — configuração básica
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw allow from 10.0.0.0/8 to any port 22  # SSH apenas da rede interna
sudo ufw allow 443/tcp   # HTTPS
sudo ufw allow 80/tcp    # HTTP (redirect para HTTPS)
sudo ufw enable
sudo ufw status verbose
```

### Passo 4 — Kernel Hardening (sysctl)

```bash
# /etc/sysctl.d/99-security.conf
cat > /etc/sysctl.d/99-security.conf << 'EOF'
# Prevenir IP spoofing
net.ipv4.conf.all.rp_filter = 1
# Ignorar ICMP redirects
net.ipv4.conf.all.accept_redirects = 0
net.ipv6.conf.all.accept_redirects = 0
# Prevenir SYN flood
net.ipv4.tcp_syncookies = 1
# Desabilitar IPv6 se não usado
net.ipv6.conf.all.disable_ipv6 = 1
# ASLR
kernel.randomize_va_space = 2
# Prevenir ptrace de processos não filhos
kernel.yama.ptrace_scope = 1
EOF
sudo sysctl -p /etc/sysctl.d/99-security.conf
```

### Passo 5 — Automação com Ansible

```yaml
# roles/hardening/tasks/main.yml
---
- name: Disable root SSH
  lineinfile:
    path: /etc/ssh/sshd_config
    regexp: '^#?PermitRootLogin'
    line: 'PermitRootLogin no'
  notify: restart sshd

- name: Apply sysctl hardening
  sysctl:
    name: "{{ item.name }}"
    value: "{{ item.value }}"
    state: present
    reload: yes
  loop:
    - { name: 'net.ipv4.tcp_syncookies', value: '1' }
    - { name: 'kernel.randomize_va_space', value: '2' }
```

## Checklist de Segurança

- [ ] Lynis score >= 75 (ou baseline documentado)
- [ ] SSH: root login desabilitado, apenas autenticação por chave
- [ ] Firewall ativo com default deny
- [ ] Serviços desnecessários desabilitados
- [ ] Kernel hardening via sysctl
- [ ] Auditd configurado para logging de eventos de segurança
- [ ] fail2ban ou equivalente para proteção de brute force

## Status de Curadoria

- **Segurança:** APPROVED
- **Licença:** REWRITTEN_ORIGINAL (baseado em CIS Benchmarks, documentação de domínio público)
- **Publicação:** OK_FOR_PUBLIC_REPO

## Observações

Referências: CIS Benchmark Linux, Lynis docs, DISA STIG, NIST SP 800-123.
