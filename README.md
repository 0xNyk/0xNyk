Building [solpq.xyz](https://solpq.xyz): open-source post-quantum readiness, wire-compatibility, and Rust engineering on Solana.

Previously co-founded [Builderz](https://github.com/builderz-labs). Member of Superteam DE.

### Solana post-quantum

The open-source stack behind [solpq.xyz](https://solpq.xyz): readiness checks, SDKs, formal proofs, on-chain prototypes, and validator benchmarks.

**Readiness, SDKs and migration**

| Repository | What it is |
| --- | --- |
| [solana-pq-readiness](https://github.com/0xNyk/solana-pq-readiness) | Post-quantum readiness index for Solana: source checks and V2 transaction tests for validators, wallets, SDKs and programs, plus a sourced upgrade roadmap. Powers [solpq.xyz](https://solpq.xyz). |
| [solana-txv2](https://github.com/0xNyk/solana-txv2) | Dependency-free TypeScript library to read and write Solana V2 transactions (SIMD-0759) with ML-DSA-44 signers. |
| [solana-pq-sdk-stack](https://github.com/0xNyk/solana-pq-sdk-stack) | TypeScript SDK stack for TxV2: Wallet Standard PQ, Sign-In With Solana PQ, Anchor PQ with off-curve ATAs, and a browser demo. |
| [solana-pq-migrate](https://github.com/0xNyk/solana-pq-migrate) | ML-DSA-44 wallet migration CLI, TypeScript SDK, and TxV2 preflight linter. |
| [edgenet-txv2-sig-harness](https://github.com/0xNyk/edgenet-txv2-sig-harness) | Rust, TypeScript, and Lean 4 harness for how Edgenet TxV2 signatures break RPC lookups, SDKs, and fixed 64-byte indexers. |

**Formal proofs and reference implementations**

| Repository | What it is |
| --- | --- |
| [solana-pq-formal-proofs](https://github.com/0xNyk/solana-pq-formal-proofs) | Lean 4 proofs for SIMD-0781, SIMD-0782, SIMD-0784, and slot-scoped pubkey deduplication. |
| [simd-0772-verifier](https://github.com/0xNyk/simd-0772-verifier) | Rust fips204 reference verifier, conformance suite, and interop tests for SIMD-0772 (post-quantum consensus safety). |
| [simd-0788-ref-impl](https://github.com/0xNyk/simd-0788-ref-impl) | Reference implementation, NIST FIPS 202 test vectors, and CU calibration for the SIMD-0788 `sol_shake256` syscall. |
| [pq-registry-lean](https://github.com/0xNyk/pq-registry-lean) | Formally verified post-quantum registry and SIMD-0782 Q-Day recovery program written in Lean 4 and compiled to sBPF v3. |
| [pokos-vector-lean](https://github.com/0xNyk/pokos-vector-lean) | Lean 4 verification of PoKoS-to-Vector post-quantum account reassignment. |
| [fd-mldsa44](https://github.com/0xNyk/fd-mldsa44) | Zero-heap AVX-512 C11 FIPS 204 ML-DSA-44 verifier with SIMD-0759 sigverify benchmarks. |
| [falcon512-diff-fuzz](https://github.com/0xNyk/falcon512-diff-fuzz) | Differential fuzzing of four Falcon-512 / FN-DSA verifiers relevant to Solana, plus a Lean 4 spec. |

**On-chain programs and recovery**

| Repository | What it is |
| --- | --- |
| [solana-pq-recovery-vault](https://github.com/0xNyk/solana-pq-recovery-vault) | Pinocchio recovery vault with an Ed25519 spending path and a hash-based WOTS+ recovery path, with Lean 4 invariants. |
| [solana-pq-multisig-treasury](https://github.com/0xNyk/solana-pq-multisig-treasury) | M-of-N post-quantum multisig treasury in Pinocchio using tweaked SHA-256 WOTS+, with Lean 4 proofs. |
| [solana-pq-oracle-quorum](https://github.com/0xNyk/solana-pq-oracle-quorum) | Post-quantum oracle and bridge guardian quorum verifier (Pyth-style 3-of-5, Wormhole-style 13-of-19) in Pinocchio. |
| [pokos-vector-prototype](https://github.com/0xNyk/pokos-vector-prototype) | Vector + PoKoS sidecar-PDA reassignment prototype with Mollusk CU and transaction-size benchmarks. |
| [solana-qday-simulator](https://github.com/0xNyk/solana-qday-simulator) | Rust simulator for the SIMD-0782 Q-Day cutover, two-stage PQ recovery, and stateful DoS checks. |

**Validator, consensus and network benchmarks**

| Repository | What it is |
| --- | --- |
| [solana-pq-benchmarks](https://github.com/0xNyk/solana-pq-benchmarks) | FN-DSA-512 SigVerify and 1,000-transaction DeFi replay, plus SIMD-0781 witness separation, FEC, and fee-curve stress tests. |
| [solana-pq-sigverify-cache](https://github.com/0xNyk/solana-pq-sigverify-cache) | ML-DSA-44 SigVerify ExpandA / expanded-pubkey cache benchmark replayed on mainnet slots. |
| [solana-pq-sigverify-dos](https://github.com/0xNyk/solana-pq-sigverify-dos) | Forged ML-DSA-44 SigVerify DoS and cache-thrashing benchmarks for SIMD-0759. |
| [solana-200ms-sigverify-dos](https://github.com/0xNyk/solana-200ms-sigverify-dos) | Multi-core C benchmark of PQ sigverify DoS saturation and stateless pre-filters in 200 ms slots. |
| [solana-pq-pubkey-dedup](https://github.com/0xNyk/solana-pq-pubkey-dedup) | Slot-scoped post-quantum pubkey deduplication prototype and mainnet benchmarks. |
| [solana-pq-witness-dos](https://github.com/0xNyk/solana-pq-witness-dos) | ML-DSA-44 shred starvation benchmark, witness-separation and byte-weighted fee patch, and SIMD draft. |
| [solana-pq-tpu-bench](https://github.com/0xNyk/solana-pq-tpu-bench) | TPU QUIC ingress, SigVerify, and Firedancer ring footprint benchmarks at 8 KiB vs 12 KiB transactions. |
| [solana-tpu-ram-shred-bench](https://github.com/0xNyk/solana-tpu-ram-shred-bench) | TPU packet-batch RAM, QUIC receive buffers, and Merkle shred / Turbine amplification across 1.2K to 12K transaction sizes. |
| [rotor-quic-pq-bench](https://github.com/0xNyk/rotor-quic-pq-bench) | Post-quantum QUIC handshakes (Firedancer) and Rotor shred fanout benchmarks, with Lean 4 proofs. |
| [jito-pq-bundle-bench](https://github.com/0xNyk/jito-pq-bundle-bench) | Jito MEV bundle and BAM benchmark for ML-DSA-44 (SIMD-0759) transactions, with Lean 4 bounds. |
| [solana-pq-consensus-bench](https://github.com/0xNyk/solana-pq-consensus-bench) | SIMD-0772 votes, Aerie Falcon-512 lattice SNARKs, and Quantumglow Ax W-OTS+ under 200 ms slots. |
| [solana-pq-vote-aggregation-bench](https://github.com/0xNyk/solana-pq-vote-aggregation-bench) | Raw SIMD-0772 ML-DSA-44 vote verification vs STARK-folded PQ signature aggregation. |
| [quantumglow-stark-bench](https://github.com/0xNyk/quantumglow-stark-bench) | Quantumglow STARK vote aggregation benchmarks (leanVM vs Plonky3 Flock), with Lean 4 proofs. |
| [quantumglow-stateful-audit](https://github.com/0xNyk/quantumglow-stateful-audit) | Stateful hash-based signature audit for Alpenglow (Quantumglow-Ax and Quantumglow-Tx), with Lean 4 proofs. |
| [shake256-vs-keccakp1600-bench](https://github.com/0xNyk/shake256-vs-keccakp1600-bench) | SBF CU and host benchmark of `sol_shake256` (SIMD-0788) vs `sol_keccak_p1600` (SIMD-0579). |

**Wallets and hardware**

| Repository | What it is |
| --- | --- |
| [solana-pq-wallet-bench](https://github.com/0xNyk/solana-pq-wallet-bench) | Wallet-signing benchmarks across native Rust, browser WASM, pure JS, Cortex-M4, and Ledger secure elements. |
| [ledger-pq-sram-bench](https://github.com/0xNyk/ledger-pq-sram-bench) | SRAM stack-watermark benchmark for post-quantum Solana signing on Ledger secure elements. |

### Agent security and other open source

- **[agent-security](https://github.com/0xNyk/agent-security)**: Transaction-signing guardrails and static security gates for Solana and EVM repositories.
- **[mission-control](https://github.com/builderz-labs/mission-control)**: Self-hosted control plane for agent runtimes.
- **[awesome-hermes-agent](https://github.com/0xNyk/awesome-hermes-agent)**: Directory for the Hermes Agent ecosystem.
- **[council-of-high-intelligence](https://github.com/0xNyk/council-of-high-intelligence)**: Multi-perspective deliberation skill for CLI coding agents.
- **[lacp](https://github.com/0xNyk/lacp)**: Local policy, evidence, and memory controls for CLI agents.
- **[xint-rs](https://github.com/0xNyk/xint-rs)**: Single-binary Rust CLI for X search and monitoring.

[solpq.xyz](https://solpq.xyz) · [@nykdotdev](https://x.com/nykdotdev)
