---
name: laravel-security-audit
description: "Checklist de auditoria de segurança para aplicações Laravel: injeção SQL, XSS, CSRF, mass assignment, configurações seguras e autenticação"
category: appsec
level: intermediário
license: CC-BY-4.0
version: 1.0
audit_status: APPROVED
---

# Laravel Security Audit

## Objetivo

Auditar segurança de aplicações Laravel verificando as vulnerabilidades mais comuns: SQL injection via Eloquent, XSS, CSRF, mass assignment, exposição de variáveis de ambiente e configurações incorretas.

## Categoria

AppSec / PHP Security

## Nível

Intermediário

## Quando Usar

- Em revisão de código de aplicações Laravel existentes
- Antes de lançar uma aplicação em produção
- Durante auditorias de segurança de sistemas legados PHP/Laravel

## Procedimento Seguro

### Área 1 — SQL Injection e Eloquent

```php
// INSEGURO — raw query sem binding
$users = DB::select("SELECT * FROM users WHERE email = '$email'");

// SEGURO — binding de parâmetros
$users = DB::select('SELECT * FROM users WHERE email = ?', [$email]);

// SEGURO — Eloquent (binding automático)
$user = User::where('email', $email)->first();

// INSEGURO — whereRaw sem binding
User::whereRaw("email = '$email'")->get();  // SQL injection!

// SEGURO — whereRaw com binding
User::whereRaw('email = ?', [$email])->get();
```

### Área 2 — Mass Assignment

```php
// INSEGURO — $fillable muito permissivo ou sem guarding
class User extends Model {
    protected $guarded = [];  // permite qualquer campo!
}

// No controller:
$user->fill($request->all());  // inclui 'is_admin', 'role', etc.

// SEGURO — allowlist explícita de campos editáveis
class User extends Model {
    protected $fillable = ['name', 'email', 'password'];
    // ou proteger campos sensíveis
    protected $guarded = ['is_admin', 'role', 'email_verified_at'];
}

// No controller — usar apenas campos necessários
$user->fill($request->only(['name', 'email']));
```

### Área 3 — XSS

```php
// Laravel escapa automaticamente em Blade com {{ }}
{{ $userInput }}     // SEGURO — escapa HTML

// Blade sem escape — usar apenas para HTML confiável
{!! $trustedHtml !!}  // RISCO — só usar com conteúdo sanitizado

// Validar e sanitizar antes de {!! !!}
$clean = Purifier::clean($html);  // HTMLPurifier
```

### Área 4 — Configuração de Produção

```bash
# .env de produção — verificações obrigatórias
APP_ENV=production
APP_DEBUG=false        # NUNCA true em produção — expõe stack trace
APP_KEY=base64:...     # gerado via php artisan key:generate

# Verificar que .env não está acessível via web
# .htaccess ou nginx deve bloquear acesso a .env

# Verificar configurações
php artisan config:clear
php artisan config:cache
```

### Área 5 — Autenticação e Sessões

```php
// Verificar middleware em rotas protegidas
Route::middleware(['auth', 'verified'])->group(function () {
    Route::get('/dashboard', [DashboardController::class, 'index']);
});

// CSRF — verificar que VerifyCsrfToken está no kernel
// app/Http/Kernel.php
protected $middlewareGroups = [
    'web' => [
        \App\Http\Middleware\VerifyCsrfToken::class,
        // ...
    ],
];

// Configuração de sessão segura
// config/session.php
'secure' => env('SESSION_SECURE_COOKIE', true),  // HTTPS only
'http_only' => true,
'same_site' => 'lax',
```

### Área 6 — Upload de Arquivos

```php
// Validar tipo por conteúdo, não apenas extensão
$request->validate([
    'avatar' => 'required|file|mimes:jpeg,png|max:2048',
]);

// Armazenar fora do public directory
$path = $request->file('avatar')->store('avatars', 'private');

// Nunca executar arquivos uploaded
// Nunca usar nome original do arquivo no sistema de arquivos
$filename = Str::uuid() . '.' . $file->extension();
```

## Checklist de Segurança Laravel

- [ ] APP_DEBUG=false em produção
- [ ] APP_KEY definida e não compartilhada
- [ ] $fillable explícito em todos os models (sem $guarded = [])
- [ ] Raw queries com binding (sem interpolação de strings)
- [ ] {!! !!} usado apenas com conteúdo sanitizado
- [ ] CSRF token presente em todos os forms web
- [ ] Cookies de sessão: secure, httpOnly, sameSite
- [ ] Uploads: validação de tipo + armazenamento fora de public/
- [ ] Rotas sensíveis protegidas com middleware auth

## Status de Curadoria

- **Segurança:** APPROVED
- **Licença:** REWRITTEN_ORIGINAL (baseado em Laravel Security docs e OWASP)
- **Publicação:** OK_FOR_PUBLIC_REPO

## Observações

Referências: Laravel Security docs, OWASP PHP Security Cheat Sheet, CWE-89 (SQL Injection).
