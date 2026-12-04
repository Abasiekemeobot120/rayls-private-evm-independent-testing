# Rayls Private EVM — Independent Testing

Independent technical research into Rayls Enygma Public testnet, private EVM transaction behaviour, privacy mechanisms, relayer operations, and on-chain evidence.

## Research objectives

- Examine what is publicly visible and what remains shielded.
- Record and independently inspect real testnet transactions.
- Investigate relayer behaviour, gas fees, and fee settlement.
- Examine encryption, ciphertext handling, and proof-verification workflows.
- Distinguish observed evidence from unverified interpretations.

## Research methodology

See [Research Methodology](research/methodology.md).

## Transaction investigations

### Transaction 01 — Shielded RLS Transfer to Jerome

- [Transaction 01 evidence record](transactions/transaction-01.md)
- Status: Partially verified.
- Transaction hash: `0x97e7f9961ae305982547e13efae72ce68a30e3a6ce140916ed404c5f8895c2aa`
- Recorded fee amount: 88.32 RLS.
- Recorded treasury allocation: 11.52 RLS.

Further transactions and verification results will be added as they are investigated.

## Evidence standard

This repository distinguishes RPC-confirmed results, explorer observations, decoded event data, source-code interpretation, user-reported observations, and unresolved questions. Successful transaction execution alone is not treated as proof of complete cryptographic correctness or privacy guarantees.
