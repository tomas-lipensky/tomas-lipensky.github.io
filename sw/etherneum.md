---
title: Etherneum
---

## Nástroje

[Truffle framework](https://truffleframework.com/) vývojové a testovací prostředí pro Ethereum smart kontrakty. Programovací jazyk Solidity  
[Ganache](https://truffleframework.com/ganache) osobní blockchain k testování smart kontraktů  
[Metamask](https://chrome.google.com/webstore/detail/metamask/nkbihfbeogaeaoehlefnkodbefgpgknn?hl=en) rozšíření pro Chrome pro komunikaci s Ethereum, používá web3 protokol  
Sublime IDE má plugin pro zvýrazňování syntaxe Solidity  

### Truffle

`npm install -g truffle` ... instalace Truffle  
`truffle migrate --reset` ... nasadí znovu smart kontrakty  
`truffle console` ... spustí Truffle konzoli

#### Konzole

`web3.eth.accounts` ... seznam Eth účtů  
`web3.eth.accounts[2]` ... konkrétní účet
