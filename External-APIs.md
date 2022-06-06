# Infura
Infura es una suite de APIs y herramientas de desarrollo para acceder de manera rápida y segura a Ethereum y redes IPFS.
En nuestro caso, nos permite conectarnos a la red de prueba de Rinkeby. Esta red de prueba o "testnet" nos permite desplegar y ejecutar operaciones sobre nuestro contrato de manera gratuita usando lo que se denominada "fake ethereum". Infura nos permite conectar nuestra proyecto al contrato inteligente usando la API de Web3j de la que hablaremos a continuación.
[Infura](https://infura.io/)

# Web3j
Web3j es una implementación de la API cliente JSON-RPC de Ethereum en Java sobre HTTP e IPC. Esta API a parte de esto, tiene una serie de herramientas para gestionar las "wallets", auto-generar clases "wrapper" a partir de un smart contract en solidity, despliegue, etc... Web3j nos permite mediante Infura interactuar con nuestro contrato inteligente, pudiendo así hacer las llamadas pertinentes o conseguir información de las transacciones ejecutadas.

[Web3j](https://docs.web3j.io/4.8.7/) y 
[Web3j Labs](https://www.web3labs.com/web3j-sdk)
