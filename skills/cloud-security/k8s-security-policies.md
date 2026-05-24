---
name: k8s-security-policies
description: "Guia de hardening e políticas de segurança para Kubernetes: RBAC, Network Policies, Pod Security Standards, secrets e auditoria de clusters"
category: cloud-security
level: avançado
license: CC-BY-4.0
version: 1.0
audit_status: APPROVED
---

# Kubernetes Security Policies

## Objetivo

Implementar políticas de segurança em clusters Kubernetes para garantir isolamento de workloads, controle de acesso granular, proteção de secrets e conformidade com benchmarks CIS Kubernetes.

## Categoria

Cloud Security / DevSecOps

## Nível

Avançado

## Quando Usar

- Ao configurar um novo cluster Kubernetes
- Ao revisar postura de segurança de cluster existente
- Antes de mover workloads para produção
- Ao preparar cluster para certificação de segurança

## Quando NÃO Usar

- Em clusters de terceiros sem autorização do administrador
- Para escalar privilégios em clusters que você não administra

## Pré-requisitos

- Acesso kubectl ao cluster (preferencial: kubeconfig de admin)
- Conhecimento básico de YAML e conceitos Kubernetes
- `kubectl`, `helm`, `kube-bench` instalados

## Procedimento Seguro

### Passo 1 — Auditoria com kube-bench

```bash
# Executar auditoria CIS Kubernetes Benchmark
kubectl apply -f https://raw.githubusercontent.com/aquasecurity/kube-bench/main/job.yaml
kubectl logs job/kube-bench
```

### Passo 2 — RBAC (Role-Based Access Control)

```yaml
# Princípio de menor privilégio — Role para leitura de pods
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: pod-reader
  namespace: production
rules:
- apiGroups: [""]
  resources: ["pods"]
  verbs: ["get", "list", "watch"]
---
# Binding para service account da aplicação
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: read-pods
  namespace: production
subjects:
- kind: ServiceAccount
  name: myapp
  namespace: production
roleRef:
  kind: Role
  name: pod-reader
  apiGroup: rbac.authorization.k8s.io
```

### Passo 3 — Network Policies (Isolamento de Rede)

```yaml
# Negar todo tráfego por padrão (default-deny)
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: default-deny-all
  namespace: production
spec:
  podSelector: {}
  policyTypes:
  - Ingress
  - Egress
---
# Permitir apenas tráfego necessário
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-frontend-to-backend
  namespace: production
spec:
  podSelector:
    matchLabels:
      app: backend
  ingress:
  - from:
    - podSelector:
        matchLabels:
          app: frontend
    ports:
    - port: 8080
```

### Passo 4 — Pod Security Standards

```yaml
# Aplicar Pod Security Standards no namespace
apiVersion: v1
kind: Namespace
metadata:
  name: production
  labels:
    pod-security.kubernetes.io/enforce: restricted
    pod-security.kubernetes.io/audit: restricted
    pod-security.kubernetes.io/warn: restricted
```

### Passo 5 — Configurações de Segurança em Pods

```yaml
spec:
  securityContext:
    runAsNonRoot: true
    runAsUser: 1000
    fsGroup: 2000
    seccompProfile:
      type: RuntimeDefault
  containers:
  - name: app
    securityContext:
      allowPrivilegeEscalation: false
      readOnlyRootFilesystem: true
      capabilities:
        drop: ["ALL"]
    resources:
      limits:
        cpu: "500m"
        memory: "256Mi"
```

### Passo 6 — Secrets Seguros

```bash
# Ativar criptografia de secrets em repouso (etcd)
# Em kubeadm — adicionar ao EncryptionConfiguration
kubectl create secret generic app-credentials \
    --from-literal=db-password="$(openssl rand -base64 32)" \
    --namespace production

# Montar como volume, não como variável de ambiente quando possível
```

## Checklist de Segurança

- [ ] kube-bench executado e falhas críticas corrigidas
- [ ] RBAC com menor privilégio para todos os service accounts
- [ ] NetworkPolicy default-deny aplicada em namespaces de produção
- [ ] Pod Security Standards em `restricted` mode
- [ ] Containers executando como non-root
- [ ] readOnlyRootFilesystem habilitado onde possível
- [ ] Secrets criptografados em repouso (etcd)
- [ ] API server com auditoria habilitada
- [ ] Imagens de container com scan de vulnerabilidades (Trivy, Grype)

## Status de Curadoria

- **Segurança:** APPROVED
- **Licença:** REWRITTEN_ORIGINAL (baseado em CIS Kubernetes Benchmark, NIST)
- **Publicação:** OK_FOR_PUBLIC_REPO

## Observações

Referências: CIS Kubernetes Benchmark, NSA/CISA Kubernetes Hardening Guide, OWASP Kubernetes Security Cheat Sheet.
