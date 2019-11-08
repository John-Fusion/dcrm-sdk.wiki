# Introduction
## What is DCRM?
Fusion's Distributed Control Rights Management (DCRM) was built to address cross-chain interoperability through a decentralized custodian model.  It uses the latest cryptography technologies in Threshold Signature Scheme (TSS) for Elliptic Curve Digital Signature Algorithm (ECDSA) to provide a distributed key generation and transaction signing algorithm.  This technology was developed for over a year, with the feedback of 4 leading cryptographers such as Rosario Gennaro and Dr. Pascal Paillier.  

## Why do I care?
With a distributed key generation and signing algorithm, **private keys are no longer a single point of failure**.  Access to wallets or any data that needs protection is now distributed among N number of parties or devices. For blockchains, which relies solely on private keys to prove ownership of assets, DCRM greatly increases the security while mitigating risk of lost keys. 

For example, if an individual loses a device with sensitive data, they can stop non-permissioned access from the device while retaining access from another sharded key they have stored elsewhere.  Or, financial organizations can implement compliance and access controls where-in both a compliance officer along with department head must sign before a trader can access funds.

## What is TSS?
Threshold Signature Scheme (TSS) is a type of Multi-Party Computation (MPC), allowing multiple parties to jointly generate a key and a signature.  None of the parties by themselves ever have a full key and none of the parties can sign without consent of the others.  TSS can be configured for m-of-n setups as well.

While often compared to Multisig (Multi Signature) algorithms, there are two key differences: 
1. Multisigs performs its cryptography on-chain, exposing details such as number of signers that weaken security. 
1. TSS signatures are treated as one signature on the blockchain, making costs of TSS signatures much cheaper. 

Furthermore, TSS is stronger than a sharded key-storage scheme--the private key is never accessible as one key. 

## What is ECDSA?
Elliptic Curve Digital Signature Algorithm (ECDSA) is an encryption algorithm used by ~80% of cryptocurrencies in the market, including the majors like Bitcoin, Ethereum, and NEO.  

# Additional Reference Material
1. [DCRM Yellow Paper](https://docs.wixstatic.com/ugd/76b9ac_4b32719f01374efdbef5f24fe08403e8.pdf)
1. [Introduction to DCRM Part 1](https://medium.com/fusionfoundation/blockchain-technology-breakthrough-pushes-the-global-financial-revolution-forward-3ec1c6630c52)
1. [Introduction to DCRM Part 2](https://medium.com/fusionfoundation/realizing-the-internet-of-value-now-closer-thanks-to-new-blockchain-technology-breakthrough-7246c80167e6)
1. [Comparison of Interoperability](https://medium.com/@kczrh/digital-assets-hit-the-wealth-management-main-stream-now-is-the-time-to-know-how-much-is-chain-fd35bb09879f)
