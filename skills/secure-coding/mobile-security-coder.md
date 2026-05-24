---
name: mobile-security-coder
description: "Desenvolvimento seguro para aplicações móveis Android e iOS: armazenamento seguro, certificate pinning, obfuscação, biometria e prevenção de vulnerabilidades OWASP Mobile Top 10"
category: secure-coding
level: avançado
license: CC-BY-4.0
version: 1.0
audit_status: APPROVED
---

# Mobile Security Coder

## Objetivo

Implementar controles de segurança em aplicações móveis Android (Kotlin/Java) e iOS (Swift), cobrindo armazenamento seguro, autenticação, comunicação de rede e prevenção das vulnerabilidades OWASP Mobile Security Testing Guide.

## Categoria

Secure Coding / Mobile Security

## Nível

Avançado

## Procedimento Seguro

### Android — Armazenamento Seguro

```kotlin
// SharedPreferences — NÃO usar para dados sensíveis
// Arquivo em /data/data/app/shared_prefs — acessível com root

// SEGURO — EncryptedSharedPreferences (Jetpack Security)
import androidx.security.crypto.EncryptedSharedPreferences
import androidx.security.crypto.MasterKey

val masterKey = MasterKey.Builder(context)
    .setKeyScheme(MasterKey.KeyScheme.AES256_GCM)
    .build()

val securePrefs = EncryptedSharedPreferences.create(
    context, "secure_prefs", masterKey,
    EncryptedSharedPreferences.PrefKeyEncryptionScheme.AES256_SIV,
    EncryptedSharedPreferences.PrefValueEncryptionScheme.AES256_GCM
)

// Armazenar e ler de forma transparente
securePrefs.edit().putString("auth_token", token).apply()
val savedToken = securePrefs.getString("auth_token", null)
```

### Android — Certificate Pinning

```kotlin
// OkHttp — certificate pinning
val client = OkHttpClient.Builder()
    .certificatePinner(
        CertificatePinner.Builder()
            .add("api.myapp.com", "sha256/hash-do-certificado-aqui=")
            .add("api.myapp.com", "sha256/hash-backup=")  // backup pin
            .build()
    )
    .build()
```

### iOS — Keychain para Dados Sensíveis

```swift
import Security

// Armazenar token no Keychain (não em UserDefaults)
func saveToKeychain(key: String, value: String) -> Bool {
    let data = value.data(using: .utf8)!
    let query: [CFString: Any] = [
        kSecClass: kSecClassGenericPassword,
        kSecAttrAccount: key,
        kSecValueData: data,
        kSecAttrAccessible: kSecAttrAccessibleWhenUnlockedThisDeviceOnly
    ]
    SecItemDelete(query as CFDictionary)
    return SecItemAdd(query as CFDictionary, nil) == errSecSuccess
}
```

### Biometria (Android)

```kotlin
import androidx.biometric.BiometricPrompt

val biometricPrompt = BiometricPrompt(this, executor, 
    object : BiometricPrompt.AuthenticationCallback() {
        override fun onAuthenticationSucceeded(result: BiometricPrompt.AuthenticationResult) {
            // Autenticação bem-sucedida — acessar dado protegido
            val cipher = result.cryptoObject?.cipher
            // usar cipher para decriptografar dado sensível
        }
        override fun onAuthenticationError(errorCode: Int, errString: CharSequence) {
            // Tratar erro
        }
    }
)
```

### Network Security Config (Android)

```xml
<!-- res/xml/network_security_config.xml -->
<?xml version="1.0" encoding="utf-8"?>
<network-security-config>
    <domain-config cleartextTrafficPermitted="false">
        <domain includeSubdomains="true">api.myapp.com</domain>
        <pin-set expiration="2027-01-01">
            <pin digest="SHA-256">hash-do-certificado=</pin>
            <pin digest="SHA-256">hash-backup=</pin>
        </pin-set>
    </domain-config>
    <base-config cleartextTrafficPermitted="false"/>
</network-security-config>
```

## Checklist OWASP Mobile

- [ ] M1: Dados sensíveis não em SharedPreferences/UserDefaults — usar Keychain/EncryptedPrefs
- [ ] M2: Sem logs com dados sensíveis em produção
- [ ] M3: Certificate pinning configurado para APIs
- [ ] M4: Autenticação via token + biometria para dados críticos
- [ ] M5: Sem hardcode de API keys ou senhas
- [ ] M7: Binary protection (obfuscação com R8/ProGuard em Android)
- [ ] M9: Sem WebViews com JavaScript habilitado sem necessidade
- [ ] Tráfego em HTTPS (sem cleartext)

## Status de Curadoria

- **Segurança:** APPROVED
- **Licença:** REWRITTEN_ORIGINAL (baseado em OWASP MSTG, Android/iOS Security Guidelines)
- **Publicação:** OK_FOR_PUBLIC_REPO
