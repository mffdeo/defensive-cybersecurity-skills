---
name: anti-reversing-techniques
description: "Técnicas defensivas de proteção de software contra engenharia reversa: obfuscação, ofuscação de strings, detecção de debugging e proteção de propriedade intelectual"
category: secure-coding
level: avançado
license: CC-BY-4.0
version: 1.0
audit_status: APPROVED_WITH_NOTES
---

# Anti-Reversing Techniques (Defensive)

## Objetivo

Implementar proteções em software **próprio** para dificultar engenharia reversa maliciosa, proteger algoritmos proprietários e propriedade intelectual. Foco em técnicas legítimas de proteção de software.

## Categoria

Secure Coding / Software Protection

## Nível

Avançado

## Quando Usar

- Em software comercial próprio que contém lógica proprietária
- Em aplicações que protegem licenças ou conteúdo DRM
- Em aplicações mobile que processam dados sensíveis localmente

## Quando NÃO Usar

- Para ocultar comportamento malicioso (este é um uso antiético e ilegal)
- Como substituto de segurança real (obscuridade ≠ segurança)

> **Princípio:** Anti-reversing defende **seu próprio software** legítimo. Não é ferramenta de ataque. Nunca use estas técnicas para esconder malware, rootkits ou comportamento enganoso.

## Técnicas Defensivas

### Técnica 1 — Obfuscação de Strings Sensíveis

```cpp
// Strings sensíveis (URLs de API, chaves) ofuscadas em tempo de compilação
// Em vez de string literal fácil de grep:
// const char* api_url = "https://license.myapp.com/verify";  // fácil de encontrar

// XOR simples com chave em tempo de compilação
constexpr char xor_key = 0x5A;
constexpr char obf_url[] = {
    ('h' ^ xor_key), ('t' ^ xor_key), ('t' ^ xor_key), ('p' ^ xor_key),
    // ... cada char XOR com a chave
};

std::string decrypt_string(const char* obf, size_t len) {
    std::string result(len, 0);
    for (size_t i = 0; i < len; i++) {
        result[i] = obf[i] ^ xor_key;
    }
    return result;
}
```

### Técnica 2 — Compilação com Proteções

```bash
# GCC/Clang — habilitar proteções binárias
CFLAGS="-O2 -fstack-protector-strong -D_FORTIFY_SOURCE=2"
LDFLAGS="-Wl,-z,relro,-z,now -pie"

# Strip symbols (remove nomes de função e variável)
strip --strip-all -o binary_protected binary_unstripped

# ProGuard (Android/Java) — obfuscação de nomes
# proguard.pro
-keep class com.myapp.MainActivity { *; }
-renamesourcefileattribute SourceFile
-keepattributes SourceFile,LineNumberTable
-obfuscationdictionary dictionary.txt
```

### Técnica 3 — Verificação de Integridade do Binário

```python
import hashlib
import sys

def verify_integrity():
    """Verificar que o binário não foi modificado."""
    expected_hash = "hash-sha256-do-binario-original"
    
    with open(sys.argv[0], 'rb') as f:
        actual_hash = hashlib.sha256(f.read()).hexdigest()
    
    if actual_hash != expected_hash:
        # Lançar exceção genérica (não revelar que é verificação de integridade)
        raise RuntimeError("Initialization failed")
```

### Técnica 4 — Proteção de Chaves Criptográficas

```
Preferir hardware/ambiente para chaves em vez de código:
- Android: KeyStore do sistema
- iOS: Secure Enclave
- Desktop: OS keychain (Credential Manager, Keychain, Secret Service)
- Server: Hardware Security Module (HSM) ou KMS

Se a chave DEVE estar no código (evitar quando possível):
- Dividir em partes (key splitting)
- Derivar de múltiplos fatores (hardware ID, usuário, seed)
- Não usar a chave diretamente — derivar via KDF
```

## Limitações Importantes

```
Anti-reversing NÃO é segurança real:
- Um atacante determinado COM tempo vai contornar qualquer proteção
- Não substitui: criptografia forte, autenticação segura, validação server-side
- Adiciona custo para o atacante, não impossibilidade

Use como camada adicional, não como único controle:
- Dados sensíveis → criptografar + anti-reversing
- Lógica de licença → validação server-side + ofuscação local
- Algoritmos proprietários → manter parts críticas server-side
```

## Status de Curadoria

- **Segurança:** APPROVED_WITH_NOTES (somente para proteção de software próprio; não para ocultar malware)
- **Licença:** REWRITTEN_ORIGINAL (técnicas de proteção de software de domínio público)
- **Publicação:** OK_FOR_PUBLIC_REPO
