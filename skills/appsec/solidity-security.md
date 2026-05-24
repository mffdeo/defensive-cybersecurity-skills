---
name: solidity-security
description: "Auditoria de segurança de smart contracts Solidity: reentrância, integer overflow, front-running, access control e análise com Slither e Mythril"
category: appsec
level: avançado
license: CC-BY-4.0
version: 1.0
audit_status: APPROVED
---

# Solidity Security

## Objetivo

Auditar smart contracts Solidity para identificar vulnerabilidades comuns (reentrância, overflow, permissões) e aplicar padrões de desenvolvimento seguro. Análise estática com Slither e Mythril em contratos locais.

## Categoria

AppSec / Blockchain Security

## Nível

Avançado

## Quando Usar

- Antes de deploy de smart contracts em mainnet
- Ao revisar contratos de terceiros (DeFi, NFTs)
- Durante desenvolvimento de contratos críticos

## Quando NÃO Usar

- Para explorar contratos em produção sem autorização

## Procedimento Seguro

### Vulnerabilidade 1 — Reentrância (CWE-841)

```solidity
// INSEGURO — reentrância clássica (como o DAO hack)
contract Vulnerable {
    mapping(address => uint) public balances;
    
    function withdraw() external {
        uint amount = balances[msg.sender];
        (bool success, ) = msg.sender.call{value: amount}("");  // callback antes do update
        require(success);
        balances[msg.sender] = 0;  // muito tarde!
    }
}

// SEGURO — Checks-Effects-Interactions pattern
contract Safe {
    mapping(address => uint) public balances;
    
    function withdraw() external {
        uint amount = balances[msg.sender];
        balances[msg.sender] = 0;  // 1. Effects (alterar estado primeiro)
        (bool success, ) = msg.sender.call{value: amount}("");  // 2. Interactions
        require(success, "Transfer failed");
    }
}

// SEGURO alternativo — ReentrancyGuard (OpenZeppelin)
import "@openzeppelin/contracts/security/ReentrancyGuard.sol";
contract SafeWithGuard is ReentrancyGuard {
    function withdraw() external nonReentrant {
        // ...
    }
}
```

### Vulnerabilidade 2 — Access Control

```solidity
// INSEGURO — sem controle de acesso
function mint(address to, uint amount) public {
    _mint(to, amount);  // qualquer um pode mintar!
}

// SEGURO — OpenZeppelin AccessControl
import "@openzeppelin/contracts/access/AccessControl.sol";
contract Token is AccessControl {
    bytes32 public constant MINTER_ROLE = keccak256("MINTER_ROLE");
    
    function mint(address to, uint amount) public onlyRole(MINTER_ROLE) {
        _mint(to, amount);
    }
}
```

### Vulnerabilidade 3 — Integer Overflow (Solidity < 0.8)

```solidity
// Em Solidity >= 0.8.0: overflow/underflow reverte automaticamente
// Para versões antigas, usar SafeMath

// SEGURO (Solidity >= 0.8.0)
uint256 balance = 100;
balance += amount;  // reverte se overflow

// Para Solidity < 0.8: usar SafeMath
import "@openzeppelin/contracts/utils/math/SafeMath.sol";
```

### Análise Estática com Ferramentas

```bash
# Slither (análise rápida)
pip install slither-analyzer
slither contracts/MyContract.sol

# Relatório detalhado
slither . --print human-summary
slither . --detect reentrancy-eth,controlled-delegatecall

# Mythril (análise simbólica — mais profunda, mais lenta)
pip install mythril
myth analyze contracts/MyContract.sol --solc-json solc-config.json

# echidna (fuzzing)
# Instalar via release: https://github.com/crytic/echidna
echidna-test contracts/ --contract MyContract --config echidna.yaml
```

## Checklist de Segurança de Smart Contracts

- [ ] Checks-Effects-Interactions em todas as funções que enviam ETH
- [ ] ReentrancyGuard em funções que enviam ETH
- [ ] Controle de acesso em todas as funções admin
- [ ] Solidity >= 0.8 ou SafeMath para aritmética
- [ ] Sem `tx.origin` para autenticação (usar `msg.sender`)
- [ ] Análise com Slither sem warnings críticos
- [ ] Análise com Mythril concluída
- [ ] Audit externo para contratos de alto valor (> $100k TVL)

## Status de Curadoria

- **Segurança:** APPROVED
- **Licença:** REWRITTEN_ORIGINAL (baseado em SWC Registry, OpenZeppelin, ConsenSys best practices)
- **Publicação:** OK_FOR_PUBLIC_REPO

## Observações

Referências: SWC Registry (Smart Contract Weakness Classification), OpenZeppelin Contracts docs, Ethereum Smart Contract Best Practices (consensys.github.io).
