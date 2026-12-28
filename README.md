# Awesome Ethereum Development [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> Curated list of Ethereum development resources

## Contents
- [Frameworks](#frameworks)
- [Libraries](#libraries)
- [Clients](#clients)
- [Tools](#tools)
- [Security](#security)
- [Testing and Devnets](#testing-and-devnets)
- [Network Upgrades & EIPs](#network-upgrades--eips)
- [L2 and Account Abstraction](#l2-and-account-abstraction)
- [Data and Indexing](#data-and-indexing)
- [Testnets](#testnets)
- [Tutorials](#tutorials)
- [IPFS](#ipfs)
- [Practices](#practices)
- [Courses](#courses)
- [Community](#community)
- [Other lists](#other-lists)
- [General](#general)

## Frameworks
- [Ape](https://github.com/ApeWorX/ape) - Python framework for compiling, testing, deploying, and interacting with smart contracts.
- [Foundry](https://github.com/foundry-rs/foundry) - Rust-based toolkit (Forge/Cast/Anvil/Chisel) for building, testing, fuzzing, and deploying Solidity contracts.
- [Hardhat](https://github.com/NomicFoundation/hardhat) - Ethereum development environment with TypeScript tests, native Solidity tests, multichain simulation, and built-in coverage; Hardhat 2 reaches [end of life](https://v2.hardhat.org/hardhat-runner/docs/reference/hardhat-2-end-of-life) at the earlier of Hegotá mainnet activation or June 1, 2027, and will not support Hegotá.
- [OpenZeppelin](https://github.com/OpenZeppelin/openzeppelin-contracts) - Library of secure smart contracts for Ethereum and other EVM chains.
- [Scaffold-ETH 2](https://github.com/scaffold-eth/scaffold-eth-2) - Open-source toolkit for building decentralized applications on Ethereum.

## Libraries
- [Alloy](https://github.com/alloy-rs/alloy) - High-performance, well-tested Ethereum Rust library with full EVM support.
- [ethers.js v6](https://github.com/ethers-io/ethers.js) - Complete Ethereum library with providers, signers, contracts, and ENS support.
- [EVM2](https://github.com/alloy-rs/evm2) - Paradigm's Rust EVM (v1.0.0, December 3, 2026) that replaces revm in Foundry 1.10 and Reth v2.9.0, with a tail-call interpreter up to 2x faster than revm and an optional JIT that is off by default.
- [Ox](https://github.com/wevm/ox) - Lightweight, modular Ethereum development library focused on low-level primitives.
- [Revm](https://github.com/bluealloy/revm) - Rust Ethereum Virtual Machine implementation focused on simplicity and performance; replaced by EVM2 in Foundry and Reth.
- [Solady](https://github.com/Vectorized/solady) - Gas-optimized Solidity library with tokens, auth, proxies, and utilities.
- [viem](https://viem.sh) - Lightweight, modular TypeScript Ethereum library with native BigInt and type inference.
- [wagmi](https://wagmi.sh) - React hooks for Ethereum built on viem, with wallet connectors and chain management.
- [web3.py](https://github.com/ApeWorX/web3.py) - Python library for interacting with Ethereum.

## Clients

### Execution Clients
- [Besu](https://github.com/besu-eth/besu) - Java/JVM execution client, Apache-licensed, enterprise-focused.
- [Erigon](https://github.com/erigontech/erigon) - Go execution client with staged sync and efficient archive storage.
- [ethrex](https://github.com/lambdaclass/ethrex) - Rust execution client by LambdaClass.
- [Geth](https://github.com/ethereum/go-ethereum) - Official Go implementation of the Ethereum protocol.
- [Nethermind](https://github.com/NethermindEth/nethermind) - C#/.NET execution client with strong plugin and metrics support.
- [Reth](https://github.com/paradigmxyz/reth) - Rust execution client focused on modularity and performance.

### Consensus Clients
- [Grandine](https://github.com/grandinetech/grandine) - Rust consensus client.
- [Lighthouse](https://github.com/sigp/lighthouse) - Rust consensus client by Sigma Prime.
- [Lodestar](https://github.com/ChainSafe/lodestar) - TypeScript consensus client by ChainSafe, browser-friendly and research-oriented.
- [Nimbus](https://github.com/status-im/nimbus-eth2) - Nim consensus client, lightweight and resource-efficient.
- [Prysm](https://github.com/OffchainLabs/prysm) - Go consensus client developed by Offchain Labs.
- [Teku](https://github.com/Consensys-Incorporated/teku) - Java consensus client by ConsenSys.

## Tools
- [evm.codes](https://www.evm.codes/) - Interactive EVM opcode and precompile reference with per-fork gas costs and a playground.
- [Remix](https://remix.ethereum.org/) - Browser-based IDE for writing, testing, and deploying smart contracts.
- [Slang](https://github.com/NomicFoundation/slang) - Nomic Foundation's independent Solidity compiler toolkit; full compiler reached alpha on November 3, 2026 as the hardhat-slang Hardhat 3 plugin.
- [Solar](https://github.com/paradigmxyz/solar) - Paradigm's Rust Solidity compiler with a fast frontend, linter, and language server that ships in Foundry; v0.3.0 (November 2, 2026) adds experimental EVM code generation, not for production.
- [Solhint](https://github.com/protofire/solhint) - Linter for Solidity with security and style rules.
- [Solidity](https://github.com/argotorg/solidity) - Compiler and language for Ethereum smart contracts; v0.9.0 ([release](https://github.com/argotorg/solidity/releases/tag/v0.9.0), December 8, 2026) is the first breaking release since 0.8.0: removes ABI coder v1, virtual modifiers, internal function pointer comparison, and pre-Constantinople EVM targets; 0.8.39 was the last 0.8.x; breaking changes now ship in smaller, more frequent releases (next: 0.10.0).
- [Sourcify](https://github.com/argotorg/sourcify) - Open-source contract verification and metadata service (server 4.3.0, November 3, 2026, security release).
- [Vyper](https://github.com/vyperlang/vyper) - Pythonic smart contract language and compiler.

## Security
- [Aderyn](https://github.com/Cyfrin/aderyn) - Rust-based Solidity static analyzer for identifying vulnerabilities.
- [BN254 Security Warning](https://blog.ethereum.org/2026/12/06/bn254-security-warning) - Ethereum Foundation advisory (December 6, 2026) that the BN254 curve behind Tornado Cash and many SNARK verifiers should be treated as insecure even against classical attackers; Ethereum L1 is unaffected, but rollups, bridges, and apps verifying BN254 proofs should re-examine defence in depth.
- [Building Secure Contracts](https://github.com/crytic/building-secure-contracts) - Guidelines and training material for writing secure smart contracts.
- [Certora Prover](https://github.com/Certora/CertoraProver) - Formal verification tool for smart contracts.
- [ChainSecurity EIP-8037/EIP-8038 Impact Assessment](https://www.chainsecurity.com/security-audit/eip-8037-eip-8038-impact-assessment/) - Public version of ChainSecurity's EF-commissioned review of how Glamsterdam's state-gas repricing affects mainnet systems (November 18, 2026): 200 findings, mostly fixed gas budgets that become insufficient, 24 needing contract upgrades or migration.
- [Echidna](https://github.com/crytic/echidna) - Property-based fuzzer for Ethereum smart contracts.
- [Ethereum Post-Quantum & AI Security](https://pq.ethereum.org/) - Official Ethereum Foundation hub tracking post-quantum and AI security work, protocol upgrade decisions, cryptographic advisories, and Hegotá migration briefs.
- [Glamsterdam Gas Invariants](https://github.com/ethereum/glamsterdam-gas-invariants) - Ethereum Foundation repo of eight contract and off-chain invariants broken by Glamsterdam's EIP-8037 and EIP-8038 gas repricing, with red flags, fixes, and an AGENTS.md audit procedure.
- [Heimdall](https://github.com/Jon-Becker/heimdall-rs) - EVM bytecode toolkit for decompiling, disassembling, and decoding unverified contracts and calldata.
- [Kontrol](https://github.com/runtimeverification/kontrol) - Formal verification tool for Ethereum smart contracts using K framework.
- [Medusa](https://github.com/crytic/medusa) - Parallel smart-contract fuzzer built on Geth with coverage-guided exploration.
- [OpenZeppelin Monitor](https://github.com/OpenZeppelin/openzeppelin-monitor) - Monitor smart contract events, functions, and transactions.
- [OWASP Smart Contract Top 10](https://scs.owasp.org/sctop10/) - Annually updated ranking of the most critical smart contract vulnerabilities, with prevention guidance.
- [safe-tx-hashes-util](https://github.com/pcaversaccio/safe-tx-hashes-util) - Verify Safe transaction and message hashes before signing.
- [Slither](https://github.com/crytic/slither) - Static analyzer for Solidity with vulnerability detectors and Python API.
- [Solidity Security Considerations](https://docs.soliditylang.org/en/latest/security-considerations.html) - Official Solidity documentation on common pitfalls such as reentrancy, gas limits, and tx.origin.

## Testing and Devnets
- [ethereum-package](https://github.com/ethpandaops/ethereum-package) - Kurtosis package for spinning up local Ethereum testnets.
- [execution-specs](https://github.com/ethereum/execution-specs) - Python execution specs and test framework for Ethereum.
- [Hardhat Amsterdam Support](https://hardhat.org/docs/reference/amsterdam-support) - Hardhat 3 guide to opting simulated networks into the experimental Amsterdam (Glamsterdam) hardfork to test contracts against EIP-7928, EIP-8037, and EIP-8038 gas changes, with state-gas dimensions in traces.
- [Wake](https://github.com/ack3-ai/wake) - Python framework for Solidity testing, fuzzing, and static analysis; Wake 5 (November 2026) embeds revm in-process and adds an MCP server so coding agents can write fuzz harnesses.

## Network Upgrades & EIPs
- [Dencun/EIP-4844](https://blog.ethereum.org/2024/02/27/dencun-mainnet-announcement) - Blob transactions ([EIP-4844](https://eips.ethereum.org/EIPS/eip-4844)) for reduced L2 data costs (March 2024).
- [EIP-8560](https://eips.ethereum.org/EIPS/eip-8560) - Consensus-layer soft fork that temporarily disables attester slashings to remove the risk of a forged BLS aggregate slashing up to 131,072 validators; activates on mainnet at epoch 501248 (January 7, 2027, 06:27:35 UTC) and ends at Izar, so every node operator must upgrade the consensus client first.
- [ERC-4337](https://ercs.ethereum.org/ERCS/erc-4337) - Account abstraction standard enabling smart contract wallets.
- [Forkcast](https://forkcast.org) - Tool for tracking and analyzing Ethereum network upgrades.
- [Fusaka/PeerDAS](https://ethereum.org/roadmap/fusaka/) - Peer data availability sampling ([EIP-7594](https://eips.ethereum.org/EIPS/eip-7594)) for L2 scaling (December 2025).
- [Glamsterdam](https://ethereum.org/roadmap/glamsterdam/) - ePBS ([EIP-7732](https://eips.ethereum.org/EIPS/eip-7732)) and block-level access lists ([EIP-7928](https://eips.ethereum.org/EIPS/eip-7928)); live on Sepolia (October 6, 2026) and Hoodi (December 15, 2026, epoch 143616); [ACDE #251](https://github.com/ethereum/pm/issues/2336) (December 17, 2026) confirmed mainnet for January 26, 2027, scheduled in [eth-clients/mainnet#20](https://github.com/eth-clients/mainnet/pull/20) at epoch 505,600 (14:40:23 UTC) with a 200M gas limit; mainnet-ready releases include [Geth v1.17.12](https://github.com/ethereum/go-ethereum/releases/tag/v1.17.12) (December 23, 2026) and [Lighthouse v9.0.0](https://github.com/sigp/lighthouse/releases/tag/v9.0.0) (December 25, 2026).
- [Hegotá](https://ethereum.org/roadmap/hegota/) - Post-quantum upgrade following Glamsterdam: frame transactions ([EIP-8141](https://eips.ethereum.org/EIPS/eip-8141)), PQ key registry ([EIP-8483](https://eips.ethereum.org/EIPS/eip-8483)), and—scheduled at [ACDE #251](https://pq.ethereum.org/briefs/acde251/) (December 17, 2026)—account-migration EIPs ([EIP-7851](https://eips.ethereum.org/EIPS/eip-7851), [EIP-8151](https://eips.ethereum.org/EIPS/eip-8151)) targeting a December 29 spec freeze (no mainnet date confirmed yet).
- [Pectra/EIP-7702](https://ethereum.org/roadmap/pectra/) - EOA account code delegation ([EIP-7702](https://eips.ethereum.org/EIPS/eip-7702)) (May 2025).
- [Shapella](https://blog.ethereum.org/2023/03/28/shapella-mainnet-announcement) - Staking withdrawals enabled (April 2023).
- [The Merge](https://ethereum.org/roadmap/merge/) - Transition from PoW to PoS (September 2022).

## L2 and Account Abstraction
- [Alto](https://github.com/pimlicolabs/alto) - TypeScript implementation of an ERC-4337 bundler.
- [Arbitrum Orbit](https://docs.arbitrum.io/launch-arbitrum-chain/overview/introduction) - Framework for building customizable L2/L3 chains on Arbitrum.
- [OP Stack](https://github.com/ethereum-optimism/optimism) - Modular framework for building Optimism-based rollups.
- [Safe Smart Account](https://github.com/safe-fndn/safe-smart-account) - Audited multisig smart account contracts that underpin Safe wallets.
- [ZK Stack](https://docs.zksync.io/zk-stack) - Framework for building sovereign ZK chains on zkSync.

## Data and Indexing
- [Blockscout](https://github.com/blockscout/blockscout) - Open-source Blockchain explorer for Ethereum networks.
- [Ponder](https://github.com/ponder-sh/ponder) - Backend framework for Blockchain applications.
- [rindexer](https://github.com/joshstevens19/rindexer) - Ethereum indexer written in Rust.
- [Xatu](https://github.com/ethpandaops/xatu) - Ethereum network monitoring and data collection tool.

## Testnets
- [Hoodi](https://blog.ethereum.org/2025/03/18/hoodi-holesky) - Current testnet for validator and protocol upgrade testing.
- [Sepolia](https://ethereum.org/developers/docs/networks/) - Recommended testnet for application and smart contract development.

## Tutorials
- [CryptoZombies](https://cryptozombies.io/) - Interactive code school for learning Solidity.
- [ethereum.org Developer Tutorials](https://ethereum.org/developers/tutorials/) - Maintained, tagged collection of Ethereum development tutorials.
- [What the Func](https://www.youtube.com/channel/UC0Wu-J4_SoFOYVKA8JRuRRg/videos) - Video tutorials on Ethereum development.

## IPFS
- [Helia](https://github.com/ipfs/helia) - TypeScript implementation of IPFS for browsers and Node.js.
- [IPFS Documentation](https://docs.ipfs.tech/) - Official IPFS documentation and guides.

## Practices
- [Consensys Smart Contract Best Practices](https://consensysdiligence.github.io/smart-contract-best-practices/) - Comprehensive guide for smart contract security.

## Courses
- [Speedrun Ethereum](https://speedrunethereum.com/) - Hands-on Solidity challenges built on Scaffold-ETH 2, from tokens to DEXs, oracles, and ZK voting.

## Community
- [/r/ethdev](https://www.reddit.com/r/ethdev/) - Ethereum development subreddit.

## Other lists
- [bekatom/awesome-ethereum](https://github.com/bekatom/awesome-ethereum) - Another curated list of Ethereum resources.

## General
- [ERC-20 Token Standard](https://ethereum.org/developers/docs/standards/tokens/erc-20/) - Official ethereum.org guide to the ERC-20 token interface.
