# Transaction 01 — Shielded RLS Transfer to Jerome

## 1. Transaction identification

| Field | Observed value |
|---|---|
| Transaction hash | `0x97e7f9961ae305982547e13efae72ce68a30e3a6ce140916ed404c5f8895c2aa` |
| Network | Rayls Enygma Public Testnet |
| Chain ID | `7295799` (`0x6f5337`) |
| Block | `26916310` |
| Block hash | `0x0a6f73c83425c05bb860ab179e8b79202665466ff495f391039f03bc75227983` |
| Timestamp | 2026-12-04 16:15:17 (+01:00), as displayed by the explorer |
| Status | Success (`0x1` receipt status) |
| Transaction method | `relay` |
| Transaction sender | `0xa5f0c684eb49866a9f62f901cd85f98a19DA0Ac8` |
| Transaction target | `0x57029f958917c80db8cce0ab02d380fe9778b6c3` |
| Gas used | `1,513,984` |
| Gas limit | `1,854,416` |
| Effective gas price | `48 Gwei` |

Explorer:
https://testnet-explorer.rayls.com/tx/0x97e7f9961ae305982547e13efae72ce68a30e3a6ce140916ed404c5f8895c2aa

## 2. User-reported operation

The user reports signing in to Enygma Public with a passkey authenticated using a mobile fingerprint, receiving faucet funds, and initiating a transfer of 20 RLS to Jerome.

The user observed a shielded balance of 4,900.05 RLS before the transfer. This is recorded as a user-interface observation, not as an independently reconstructed on-chain balance.

The user reports that the end-to-end operation took less than 13 seconds. This is distinct from the explorer's reported chain confirmation time.

## 3. Independently checked network and receipt data

The official testnet RPC returned chain ID `0x6f5337`, corresponding to decimal `7295799`.

The transaction receipt returned:
- `status`: `0x1` (successful execution).
- `blockNumber`: `0x19ab5d6` (26,916,310).
- `gasUsed`: `0x171a00` (1,513,984).
- `effectiveGasPrice`: `0xb2d05e000` (48 Gwei).

The transaction was submitted by the relayer address shown above. The receipt identifies the transaction target as `0x57029f958917c80db8cce0ab02d380fe9778b6c3`.

The transaction input begins with selector `0x28fbd055`. The full calldata contains encoded data that has not been independently decoded in this record.

## 4. Public token transfer log

Receipt log index 8 contains a standard ERC-20 `Transfer` event emitted by:

`0x07e17e17e17e17e17e17e17e17e17e17e17e17ea`

The event records:
- From: `0xa5f0c684eb49866a9f62f901cd85f98a19DA0Ac8`
- To: `0x71AF09966CBED4434ccA97c40Fa38B8083548B95`
- Amount: `11.52` tokens.

A read-only `symbol()` call returned `RLS`; `decimals()` returned `18`. The public transfer amount therefore decodes to **11.52 RLS**.

This is the public ERC-20 transfer recorded in the receipt. It should not be treated as a reconstruction of the encrypted shielded payment amount.

## 5. Fee settlement event

The overall application gas fee was **88.32 RLS**.

The `FeeSettled` event records `amount = 88.32` RLS and `treasuryPart = 11.52` RLS. The 11.52 RLS treasury allocation is attributed to the Rayls Foundation.

The separate ERC-20 `Transfer` log also records 11.52 RLS. Its decoded recipient is `0x71AF09966CBED4434ccA97c40Fa38B8083548B95`, identified in the transaction notes as Jerome's address. The relationship between this transfer log and the treasury allocation requires further address-level reconciliation.

The previously discussed alternative fee figures are excluded from this record.

## 6. Gas observations

The receipt reports gas usage of 1,513,984 at an effective gas price of 48 Gwei.

The product of those values is 0.072671232 native gas-token units. The explorer displayed a transaction fee of 0.072671232 USDr. The denomination displayed by the explorer has not been independently reconciled with the network's native gas-token accounting in this investigation.

The user-reported application fee and the chain execution fee are separate observations and should not be conflated.

## 7. Source-code context

The supplied `EnygmaRelay.sol` source declares the `FeeSettled` event and shows that `_settle()`:
1. obtains the action fee from `EnygmaFeeTable`;
2. checks the amount against the minimum when priced;
3. obtains the relayer and treasury portions from `splitFee()`;
4. performs the applicable token transfers; and
5. emits `FeeSettled`.

The supplied source is useful for interpreting the event structure. A source-code match to the deployed runtime bytecode has not been established in this record. The implementation of `EnygmaFeeTable.splitFee()` has not yet been inspected.

## 8. Evidence classification

| Claim | Evidence status |
|---|---|
| Transaction succeeded | Independently checked against RPC receipt |
| Block number and block hash | Independently checked against RPC receipt |
| Relayer submitted the transaction | Independently checked against transaction and receipt |
| Public transfer of 11.52 RLS | Independently decoded from receipt log and token metadata |
| `FeeSettled` event values | Decoded from receipt log using the supplied event declaration |
| User initiated a 20 RLS transfer | User-reported operation |
| Pre-transfer shielded balance of 4,900.05 RLS | User-reported interface observation |
| End-to-end completion under 13 seconds | User-reported observation |
| Overall fee and treasury allocation | Event records 88.32 RLS overall and 11.52 RLS treasury allocation |
| Full encrypted payment reconstruction | Not yet performed |
| Source-to-deployed-bytecode equivalence | Not yet established |

## 9. Limitations and claim boundary

This transaction record establishes successful execution, the relayer-submitted transaction, the public token transfer log, and the decoded fee-settlement event values.

It does not independently reconstruct the encrypted shielded transfer, prove the full note lifecycle, identify all cryptographic inputs, or establish that the supplied source is byte-for-byte equivalent to the deployed contract.

The event records the 88.32 RLS overall fee and 11.52 RLS treasury allocation. Reconciliation of the separate Transfer log recipient and deployed fee implementation remains outstanding.

## 10. Status

Transaction 01: **Partially verified; documentation drafted.**

The remaining transfer-recipient reconciliation, fee implementation review, and additional cryptographic checks are explicitly outstanding. Transaction 02 should begin only after this record has been reviewed and committed.

## 11. Additional verification assessment

| Check | Current status | Remaining evidence |
|---|---|---|
| Public versus shielded visibility | Partially verified | Trace encrypted payment data and document what the public chain does not disclose |
| ML-KEM-768 and AES-256-GCM usage | Not verified for this transaction | Identify implementation and trace its use |
| Corrupted ciphertext rejection | Not performed | Controlled malformed-ciphertext test |
| Browser-side proof generation | Not independently traced | Identify and observe the browser proof-generation path |
| On-chain proof acceptance | Transaction succeeded; proof path not isolated | Trace the deployed verification path |
| Relayer and gas behaviour | Partially verified | Reconcile fee accounting and token movements |
| Fee event values | Verified from receipt log | Reconcile the separate Transfer log recipient and deployed implementation |

These are additional research tasks, not claims that the transaction has already passed each check.

## 12. Updated status

Transaction 01 remains **partially verified**.

The successful receipt, relayer submission, 88.32 RLS overall fee event value, 11.52 RLS treasury allocation, and separate public transfer log have been documented. The encrypted payment reconstruction, cryptographic implementation checks, malformed-ciphertext test, proof-path trace, and complete fee reconciliation remain outstanding.
