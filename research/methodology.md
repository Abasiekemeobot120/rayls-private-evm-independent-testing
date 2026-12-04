# Independent Verification Methodology

## 1. Objective

This research independently examines Enygma Public testnet transaction behaviour, focusing on shielded transfers, transaction visibility, fee accounting, cryptographic processing, and on-chain verification.

The investigation aims to distinguish directly observed behaviour from conclusions supported by transaction data, source code, and official technical documentation.

## 2. Evidence Categories

Evidence will be classified into four categories:

- **User-interface observation:** Behaviour and values displayed by the Enygma Public application during testing.
- **Explorer evidence:** Transaction receipts, block information, contract calls, logs, events, and available execution traces.
- **Source-code evidence:** Relevant contract, wallet, cryptographic, and verifier implementations inspected independently.
- **Documentation evidence:** Explanations and specifications published in official Rayls documentation.

These categories will not be treated as interchangeable.

## 3. Transaction Verification

For each transaction, record:

- Transaction number and operation type.
- Transaction hash.
- Sender and recipient information where available.
- Intended transfer amount.
- Transaction status and block number.
- Timestamp and measured end-to-end completion time.
- Displayed transaction fee and fee breakdown.
- Relevant contract interactions.
- Observable event logs and state changes.
- Information visible or concealed in public explorer data.

## 4. Cryptographic Verification

Where the implementation and available evidence permit, inspect:

- Shielded note construction and encryption.
- Cryptographic algorithms and parameters.
- Zero-knowledge proof generation and verification.
- Commitment creation and Merkle-tree updates.
- Nullifier generation and spent-note checks.
- Public transaction inputs, events, and execution traces.

A transaction hash alone does not establish how its private data was encrypted. Cryptographic claims require examination of the relevant implementation and, where feasible, reproducible tests.

## 5. Fee Verification

Record the fee displayed by the application separately from:

- On-chain gas usage and gas price.
- Relayer-related transfers.
- Any separately identified protocol or foundation commission.

Do not classify a token transfer as a fee without supporting evidence from the transaction, contract implementation, or official documentation.

## 6. Evidence Integrity

- Preserve complete transaction hashes and contract addresses.
- Record the network and block number.
- Preserve relevant screenshots and explorer references.
- Use read-only inspection wherever possible.
- Do not publish private keys, passkeys, recovery phrases, or other credentials.
- Do not modify or deploy contracts during observational testing unless a separate test explicitly requires it.

## 7. Claim Boundaries

A successful testnet transaction does not establish production security, institutional readiness, continuous availability, or resistance to all attacks.

Explorer visibility does not, by itself, prove the complete confidentiality properties of the protocol.

Conclusions will be limited to the specific transactions, code paths, documentation, and test conditions examined.

## 8. Transaction Scope

The initial investigation targets ten transactions across the available Enygma Public operations. Each transaction will be documented separately before the final comparative analysis.

## 9. Relayer Architecture and Verification

The relayer is a central transaction-submission component in Enygma Public. It must be investigated independently rather than treated as an ordinary sender address.

The investigation will establish:

- How the wallet constructs and submits a transaction request to the relayer.
- What transaction data the relayer receives.
- Whether the relayer can identify the sender, recipient, transfer amount, token and fee.
- How the relayer validates or prices a transaction before submission.
- Which account signs and broadcasts the blockchain transaction.
- How the relayer pays network gas and recovers the fee from the user's shielded balance.
- How the Rayls Foundation commission is calculated, transferred and accounted for.
- Whether the payment and associated fee are submitted together.
- What happens when relaying fails, a fee is insufficient, or a proof is invalid.

The investigation will distinguish the relayer's application-level request from the on-chain transaction it eventually submits.

## 10. End-to-End Transaction Lifecycle

For each supported operation, reconstruct the transaction lifecycle using documentation, source code and observable evidence.

For shielded payments, investigate:

1. Passkey authentication and account-key derivation.
2. Recipient public-key lookup through the account registry.
3. Selection of existing shielded notes.
4. Construction and encryption of recipient and change notes.
5. Zero-knowledge proof generation in the browser.
6. Nullifier and commitment construction.
7. Shielded RLS gas-payment proof and fee calculation.
8. Relayer request validation and transaction submission.
9. Smart-contract proof verification.
10. Nullifier recording and Merkle-tree commitment updates.
11. Recipient note discovery and decryption.
12. Auditor access to the payment information.

Do not assume that every operation follows this exact lifecycle. Shielding, unshielding, swaps and DvP must each be reconstructed according to their own implementation.

## 11. Smart Contract and Cryptographic Implementation

Identify the deployed contracts and their verified source code where available.

Inspect the relevant functions, events, state variables and execution paths for:

- Note creation and spending.
- Commitment insertion.
- Nullifier validation.
- Merkle-tree membership and proof verification.
- Relayer authorization and fee handling.
- Token transfers into and out of vaults.
- Swap and DvP settlement.
- Auditor view-key access.

Identify the cryptographic libraries, algorithms, parameters and circuit implementations actually used by the tested deployment.

Where possible, compare the implementation with reproducible test cases. Document unavailable source code, unverified bytecode and other barriers to independent verification.

## 12. Additional Transaction Types

The ten-transaction investigation will cover the available operations, subject to testnet functionality and successful execution:

- Shielding.
- Unshielding.
- Shielded transfers.
- Private swaps.
- Delivery-versus-Payment (DvP).
- Other available payment or account methods, including Mama Send.

Each operation will have its own transaction record and verification questions. Do not assume that similar interface actions use identical contract methods or settlement paths.

## 13. Verification Standard

A mechanism will be described as independently verified only when the available evidence supports the specific claim.

For example:

- Explorer evidence can establish observable transaction inputs, logs, status and state changes.
- Source-code inspection can establish how a function is implemented.
- Reproducible tests can establish observed behaviour under stated conditions.
- Documentation establishes the published design, not necessarily the behaviour of every deployed component.

Where the evidence does not permit a conclusion, record the limitation explicitly.
