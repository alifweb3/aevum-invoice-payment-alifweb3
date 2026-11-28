# Invoice Payment on Aevum Testnet

On-chain invoice system using tUSD8.

Contract Address (Aevum Testnet): 
`0xA2103bCcFb615910dd8305A0392c90163ABBb530`

tUSD8 Token: 
`0x456569838f1d43009A91ebA4263147Afd7233483`

## How it works
1. Merchant calls `createInvoice(payee, amount, description)`
2. Payer calls `payInvoice(id)` after approving tUSD8
3. tUSD8 is transferred directly to the payee

Demo video:
https://youtu.be/qomvld6WlPc

## Tech
- Solidity
- Remix
- Aevum Testnet (Chain ID 44005)
