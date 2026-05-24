---
name: mtls-configuration
description: "Configuração de mTLS (mutual TLS) para autenticação bidirecional entre serviços, incluindo geração de certificados, nginx, Istio e troubleshooting"
category: cloud-security
level: avançado
license: CC-BY-4.0
version: 1.0
audit_status: APPROVED
---

# mTLS Configuration

## Objetivo

Implementar autenticação mútua via TLS (mTLS) para comunicação segura entre serviços, garantindo que tanto o cliente quanto o servidor se autentiquem com certificados, eliminando a necessidade de credenciais compartilhadas entre serviços internos.

## Categoria

Cloud Security / Network Security

## Nível

Avançado

## Quando Usar

- Comunicação entre microserviços em service mesh
- APIs internas que não devem ser acessíveis sem certificado cliente
- Integração entre sistemas de parceiros com PKI compartilhada
- Ambientes que exigem Zero Trust Network Access

## Quando NÃO Usar

- Para usuários finais (use OAuth2/OIDC)
- Quando o overhead de gerenciamento de certificados supera o benefício

## Pré-requisitos

- `openssl` instalado
- Acesso ao servidor nginx ou configuração do service mesh
- Conhecimento básico de PKI (CA, certificados, cadeia de confiança)

## Procedimento Seguro

### Passo 1 — Criar CA e Certificados (ambiente de lab)

```bash
# Criar CA raiz (guarde a chave privada com segurança)
openssl genrsa -aes256 -out ca.key 4096
openssl req -new -x509 -days 3650 -key ca.key -out ca.crt \
    -subj "/CN=Internal-CA/O=MyOrg/C=BR"

# Criar certificado do servidor
openssl genrsa -out server.key 2048
openssl req -new -key server.key -out server.csr \
    -subj "/CN=api.internal/O=MyOrg"
openssl x509 -req -days 365 -in server.csr -CA ca.crt -CAkey ca.key \
    -CAcreateserial -out server.crt

# Criar certificado do cliente (serviço que vai se conectar)
openssl genrsa -out client.key 2048
openssl req -new -key client.key -out client.csr \
    -subj "/CN=service-a/O=MyOrg"
openssl x509 -req -days 365 -in client.csr -CA ca.crt -CAkey ca.key \
    -CAcreateserial -out client.crt

# Verificar certificados
openssl verify -CAfile ca.crt server.crt
openssl verify -CAfile ca.crt client.crt
```

### Passo 2 — Nginx com mTLS

```nginx
server {
    listen 443 ssl;
    server_name api.internal;

    ssl_certificate      /etc/ssl/server.crt;
    ssl_certificate_key  /etc/ssl/server.key;
    ssl_client_certificate /etc/ssl/ca.crt;
    ssl_verify_client    on;           # exige certificado cliente
    ssl_verify_depth     2;

    ssl_protocols       TLSv1.2 TLSv1.3;
    ssl_ciphers         HIGH:!aNULL:!MD5;
    ssl_session_timeout 1d;

    location / {
        # Passar CN do certificado para a aplicação
        proxy_set_header X-SSL-Client-CN $ssl_client_s_dn_cn;
        proxy_pass http://backend;
    }
}
```

### Passo 3 — Istio Service Mesh (Kubernetes)

```yaml
# Ativar mTLS em todo o namespace (STRICT mode)
apiVersion: security.istio.io/v1beta1
kind: PeerAuthentication
metadata:
  name: default
  namespace: production
spec:
  mtls:
    mode: STRICT  # rejeita conexões sem certificado válido
---
# Autorização: service-a pode chamar service-b
apiVersion: security.istio.io/v1beta1
kind: AuthorizationPolicy
metadata:
  name: allow-service-a
  namespace: production
spec:
  selector:
    matchLabels:
      app: service-b
  rules:
  - from:
    - source:
        principals: ["cluster.local/ns/production/sa/service-a"]
```

### Passo 4 — Testar Conectividade mTLS

```bash
# Teste com certificado cliente correto (deve funcionar)
curl --cacert ca.crt \
     --cert client.crt \
     --key client.key \
     https://api.internal/health

# Teste sem certificado (deve falhar com 400)
curl --cacert ca.crt \
     https://api.internal/health
# Expected: 400 No required SSL certificate was sent
```

## Checklist de Segurança

- [ ] CA privada protegida com senha forte e acesso restrito
- [ ] Certificados com validade adequada (máx 1 ano para serviços)
- [ ] Rotação de certificados automatizada (cert-manager no K8s)
- [ ] CRL ou OCSP configurado para revogação
- [ ] Apenas TLS 1.2+ permitido
- [ ] CN do certificado validado pela aplicação (não apenas pelo TLS handshake)

## Status de Curadoria

- **Segurança:** APPROVED
- **Licença:** REWRITTEN_ORIGINAL (baseado em RFC 5246, RFC 8446, documentação nginx/Istio)
- **Publicação:** OK_FOR_PUBLIC_REPO

## Observações

Referências: RFC 8446 (TLS 1.3), nginx SSL docs, Istio mTLS docs, cert-manager.io.
