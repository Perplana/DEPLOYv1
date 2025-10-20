# DEPLOYv1
# Perc Protocol

**A sharded perpetual exchange protocol built on Solana — forked code courtesy of [@aeyakovenko](https://x.com/aeyakovenko) & powered by [@OrderlyNetwork](https://x.com/OrderlyNetwork).**

---

## ⚙️ Overview

**Perc Protocol** is a next-generation **sharded perpetual exchange** that scales with Solana’s speed and parallelism.  
By leveraging **sharding**, **low-latency order routing**, and **Orderly Network liquidity**, Perc achieves sub-millisecond execution and global scalability for derivatives trading.

---

## 🚀 Features

- **Sharded Matching Engine** — Parallel order books for optimized throughput.  
- **Cross-Shard Settlement** — Instant reconciliation across multiple liquidity layers.  
- **Orderly Integration** — Deep liquidity and institutional execution via @OrderlyNetwork.  
- **Solana Native** — Built with Solana’s runtime for unmatched performance.  
- **Modular Architecture** — Easily extendable modules for perps, options, and synthetics.

---

## 🧠 Architecture

Each shard operates as a self-contained matching engine, communicating via a unified router that aggregates global liquidity and ensures deterministic finality.

---

## 🧩 Components

| Component | Description |
|------------|-------------|
| `perc-core` | Core smart contracts for order execution and settlement |
| `perc-router` | Routes orders between shards and manages synchronization |
| `perc-ui` | Frontend interface for traders |
| `perc-sdk` | Developer toolkit for integration |

---

## 🧪 Development

```bash
# Clone the repo
git clone https://github.com/your-org/perc-protocol.git

# Enter the directory
cd perc-protocol

# Install dependencies
yarn install

# Run local validator
solana-test-validator

# Deploy contracts
anchor deploy

