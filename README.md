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

### Transaction 02 — Rayls Sovereign Local Private EVM Transfer

[Read the Transaction 02 investigation](transactions/transaction-02.md)

Status: Completed local transaction and participant RPC comparison.

Transaction hash: `0xbcbee65e4cb19925a9d91d832c0a226924e8530018985e99a6f904006e125a29`

The investigation records a successful transaction on Participant A, its USDr transfer evidence, and the absence of the transaction and receipt from the queried Participant B RPC endpoint. Conclusions are limited to the tested local environment and RPC observations.

Further transactions and verification results will be added as they are investigated.

## Evidence standard

This repository distinguishes RPC-confirmed results, explorer observations, decoded event data, source-code interpretation, user-reported observations, and unresolved questions. Successful transaction execution alone is not treated as proof of complete cryptographic correctness or privacy guarantees.
