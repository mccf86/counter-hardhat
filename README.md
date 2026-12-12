# Counter — Hardhat 3

Contrato inteligente de contador em Solidity, desenvolvido na disciplina **PGENE574 — Web3: Aplicações Descentralizadas em Diferentes Arquiteturas de Blockchain** (PPGEE, Aulas 14 a 16).

## O contrato

[`contracts/Counter.sol`](contracts/Counter.sol) mantém um contador (`int64`) com regras de pagamento e encerramento:

| Função | Descrição |
|---|---|
| `constructor(int64 startValue)` | `payable`; define o valor inicial e o `owner`. O `msg.value` vira saldo inicial. |
| `increment()` / `decrement()` | `payable`; exigem taxa mínima de `0.01 ether` (`FEE_WEI`). |
| `finalize()` | Só o `owner`; exige `count >= 3` e saldo `>= 0.01 ether`. Transfere todo o saldo ao dono e trava o contrato (`owner = address(0)`). |

Inclui um *reentrancy guard* (`nonReentrant`) feito à mão.

## Estrutura

```
contracts/          Contrato Counter e esqueleto de teste em Solidity (forge-std)
test/               Testes em TypeScript (Mocha + Chai + ethers)
scripts/deploy.ts   Script de deploy
ignition/modules/   Módulo do Hardhat Ignition
hardhat.config.ts   Configuração (redes local, BSC Testnet, Sepolia)
```

## Como usar

Requisitos: Node.js 22+.

```bash
npm install
cp .env.example .env    # preencha suas variáveis
npm run compile
npm test
```

### Deploy

```bash
# rede local (em outro terminal: npx hardhat node)
npm run deploy:local

# BSC Testnet (chainId 97)
npm run deploy:bsctest
```

## Testes

`test/Counter.tests.ts` cobre: estado inicial, incremento, decremento e as falhas de `finalize` (saldo insuficiente, não-owner, contador baixo), além do encerramento com sucesso.

> ⚠️ Use apenas carteiras de teste. Nunca coloque chaves privadas reais no repositório.
