---
name: memory-safety-patterns
description: "Padrões defensivos de segurança de memória em C, C++ e Rust: prevenção de buffer overflow, use-after-free, integer overflow e análise com ferramentas de sanitização"
category: secure-coding
level: avançado
license: CC-BY-4.0
version: 1.0
audit_status: APPROVED
---

# Memory Safety Patterns

## Objetivo

Implementar padrões de código seguro que previnam vulnerabilidades de memória em C/C++ e demonstrar como Rust oferece garantias em tempo de compilação. Cobre buffer overflow, use-after-free, integer overflow e double free.

## Categoria

Secure Coding / Systems Security

## Nível

Avançado

## Quando Usar

- Em projetos C/C++ com processamento de dados externos
- Durante code review de código nativo
- Ao migrar código C/C++ para Rust
- Em análise de segurança de firmware ou código embarcado

## Quando NÃO Usar

- Para explorar vulnerabilidades em software de terceiros

## Procedimento Seguro

### Padrão 1 — Prevenção de Buffer Overflow (C)

```c
// INSEGURO — gets() e strcpy() sem verificação de tamanho
char buf[256];
gets(buf);           // NUNCA usar — sem limite de tamanho
strcpy(buf, input);  // NUNCA usar — sem verificação de tamanho

// SEGURO — funções com limite explícito
char buf[256];
fgets(buf, sizeof(buf), stdin);  // lê no máximo sizeof(buf)-1 chars

// strncpy tem armadilha: não garante null-termination
strncpy(buf, input, sizeof(buf) - 1);
buf[sizeof(buf) - 1] = '\0';  // garantir terminação

// Melhor: snprintf
snprintf(buf, sizeof(buf), "%s", input);  // sempre null-termina
```

### Padrão 2 — Verificação de Integer Overflow

```c
#include <limits.h>

// INSEGURO — overflow silencioso
size_t total = n_items * item_size;  // overflow se n_items * item_size > SIZE_MAX
void *buf = malloc(total);

// SEGURO — verificar antes de multiplicar
if (n_items > 0 && item_size > SIZE_MAX / n_items) {
    // overflow would occur
    return NULL;
}
size_t total = n_items * item_size;

// Ou usar funções seguras (C23 / compiler builtins)
size_t total;
if (__builtin_mul_overflow(n_items, item_size, &total)) {
    return NULL;
}
```

### Padrão 3 — Gerenciamento Seguro de Memória em C++

```cpp
// INSEGURO — raw pointers e gerenciamento manual
void process(int n) {
    int *buf = new int[n];
    // se exception ocorrer aqui, buf vaza (memory leak)
    process_data(buf, n);
    delete[] buf;  // esquecido facilmente
}

// SEGURO — smart pointers (C++11+)
#include <memory>
#include <vector>

void process(int n) {
    auto buf = std::make_unique<int[]>(n);  // auto-deletado ao sair do escopo
    // ou melhor ainda:
    std::vector<int> vec(n);  // gerencia tamanho e memória automaticamente
    process_data(vec.data(), vec.size());
}  // memória liberada automaticamente aqui
```

### Padrão 4 — Rust: Segurança de Memória em Compile-Time

```rust
// Use-after-free é impossível em Rust — borrow checker previne
fn example() {
    let s = String::from("hello");
    let r = &s;         // empréstimo imutável
    println!("{}", r);  // OK
    drop(s);            // ERROR: não pode dropar enquanto r existe
    // println!("{}", r);  // compilação falha aqui
}

// Buffer overflow detectado em tempo de execução (panic)
fn safe_access(v: &[i32], i: usize) -> i32 {
    v[i]  // panic com mensagem clara se i >= v.len()
    // sem UB (undefined behavior)
}

// Inteiros overflow em debug (panic) e wrapping em release
let x: u8 = 255_u8.wrapping_add(1);  // 0 — explícito e documentado
```

### Ferramentas de Análise

```bash
# AddressSanitizer (C/C++) — detecta buffer overflow, use-after-free em runtime
gcc -fsanitize=address -g -O1 program.c && ./a.out

# UndefinedBehaviorSanitizer
gcc -fsanitize=undefined -g program.c && ./a.out

# Valgrind — detecta memory leaks e erros de memória
valgrind --leak-check=full --error-exitcode=1 ./program

# cppcheck — análise estática C/C++
cppcheck --enable=all --error-exitcode=1 src/
```

## Checklist de Segurança

- [ ] Sem uso de gets(), strcpy(), sprintf() sem tamanho
- [ ] Verificação de integer overflow antes de operações de tamanho
- [ ] Smart pointers em C++ (unique_ptr, shared_ptr)
- [ ] ASan/UBSan habilitados em builds de teste
- [ ] Valgrind executado regularmente
- [ ] Código revisado por pares com foco em memória

## Status de Curadoria

- **Segurança:** APPROVED
- **Licença:** REWRITTEN_ORIGINAL (baseado em CWE, SEI CERT C Coding Standard)
- **Publicação:** OK_FOR_PUBLIC_REPO

## Observações

Referências: SEI CERT C Coding Standard, CWE-120/121/416, Rust Book (Ownership), AddressSanitizer docs.
