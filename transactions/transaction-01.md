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

The transaction input begins with selector `0x28fbd055` (`relay`). The calldata was decoded from `evidence/transaction-01-calldata.txt`. It contains one nested call to `0x97b5d78dbe06d8c8c843f87b5aa2d8587b890795`, using selector `0xaacd552c` (`transferV2`). The nested calldata is 4,900 bytes.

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

The overall application fee was **88.32 RLS**.

The `FeeSettled` event records `amount = 88.32` RLS and `treasuryPart = 11.52` RLS. The event labels this amount `treasuryPart`. The available evidence does not independently identify the deployed treasury recipient or establish its attribution to the Rayls Foundation.

The separate ERC-20 `Transfer` log also records 11.52 RLS. Its decoded recipient is `0x71AF09966CBED4434ccA97c40Fa38B8083548B95`, identified in the transaction notes as Jerome's address. The relationship between this transfer log and the treasury allocation requires further address-level reconciliation.

The previously discussed alternative fee figures are excluded from this record.

## 6. Gas observations

The receipt reports gas usage of 1,513,984 at an effective gas price of 48 Gwei.

The product of those values is 0.072671232 native gas-token units. The explorer displayed a transaction fee of 0.072671232 USDr. The denomination displayed by the explorer has not been independently reconciled with the network's native gas-token accounting in this investigation.

The user-reported application fee and the chain execution fee are separate observations and should not be conflated.

## 7. Source-code context

The verified `EnygmaRelay` source declares `FeeSettled` and shows that `_settle()` obtains the fee split, performs applicable token transfers, and emits the event. The relay source also checks relayer authorization and the signed rate before executing permitted target calls.

The nested calldata identifies `Erc20CoinVault.transferV2`. The Enygma source repository was inspected at commit `8f03f58cf6e58e882736a4088f958f8fbb993a0a`.

In that pinned source:

- `transferV2` checks that both ciphertext arrays match the proof receipt's output count.
- It checks receipt conditions, verifies the proof through the configured verifier, checks the ciphertext hash, nullifies the input, inserts output commitments, and emits encrypted-note events.
- The one-input, three-output, 10-element public statement shape maps to the relayer-fee payment circuit, verifier-key identifier (VK slot) `3`.
- The payment statement layout places the ciphertext hash at offset `9`.
- `CiphertextHash.ofNotes` computes `keccak256(abi.encode(ciphertextI,ciphertextII))` reduced modulo the BN254 scalar field. `transferV2` compares this value with the proof statement.

These are findings from the pinned source. A byte-for-byte match between that vault source and the deployed nested target has not been established. The successful transaction alone does not establish that the deployed vault used this exact implementation.

## 8. Evidence classification

| Claim | Evidence status |
|---|---|
| Transaction succeeded | Independently checked against RPC receipt |
| Block number and block hash | Independently checked against RPC receipt |
| Relayer submitted the transaction | Independently checked against transaction and receipt |
| Public transfer of 11.52 RLS | Independently decoded from receipt log and token metadata |
| `FeeSettled` event values | Decoded from receipt log using the event declaration |
| User initiated a 20 RLS transfer | User-reported operation; recipient amount not independently reconstructed |
| Pre-transfer shielded balance of 4,900.05 RLS | User-reported interface observation |
| End-to-end completion under 13 seconds | User-reported observation |
| `FeeSettled` amount and `treasuryPart` | Decoded from receipt log; recipient identity not independently established |
| Nested `transferV2` call and proof/ciphertext structure | Independently decoded from transaction calldata |
| Circuit selection and ciphertext-hash logic | Pinned source-code analysis; deployed vault equivalence not established |
| 1,088-byte and 108-byte ciphertext entries | Independently observed in calldata |
| Exact cryptographic processing and recipient decryption | Not established |
| Source-to-deployed-bytecode equivalence for nested vault | Not established |

## 9. Limitations and claim boundary

This record establishes successful transaction execution, the relayer-submitted transaction, the public ERC-20 transfer log, the `FeeSettled` event values, and the decoded nested `transferV2` calldata structure.

The calldata contains eight 32-byte proof words, a 10-element public statement, one input, three outputs, three 1,088-byte `ciphertextI` entries, and three 108-byte `ciphertextII` entries. The 1,088-byte length matches the standard ML-KEM-768 ciphertext size, but length alone does not prove ML-KEM generation or successful decapsulation.

The pinned Go source's `EncryptPayload` helper constructs AES-GCM output from a 12-byte nonce, 64-byte plaintext, and 16-byte authentication tag, giving 92 bytes. The inspected payment-prover call sites assign this helper output directly to `EncTxData`. That does not explain the 108-byte entries in this transaction. The inspected relayer validator accepts non-empty sealed payloads up to a maximum; it does not require 108 bytes. The discrepancy remains unresolved. No padding, framing, or alternate encoding explanation is assumed.

The pinned vault source traces `transferV2` through receipt checks, proof verification, ciphertext-hash validation, nullification, and commitment insertion. It maps the observed one-input, three-output, 10-element statement shape to the relayer-fee circuit, VK slot `3`. This is source-level analysis; equivalence between the pinned vault source and the deployed nested target has not been established.

The `FeeSettled` event reports 88.32 RLS overall and 11.52 RLS as `treasuryPart`. A separate 11.52 RLS `Transfer` log names Jerome's address as recipient. Their equal amounts do not establish that they represent the same movement. The deployed fee implementation and treasury-recipient relationship remain unreconciled.

This investigation does not independently reconstruct the recipient's decrypted note, prove that Jerome received exactly the user-requested 20 RLS, establish the complete note lifecycle, or demonstrate byte-for-byte equivalence between the pinned vault source and the deployed nested target.

## 10. Status

Transaction 01: **Partially verified; calldata and pinned-source investigation documented.**

The transaction, nested call, proof-receipt structure, and selected circuit path have been investigated. Remaining work includes deployed-vault equivalence, the 108-byte payload discrepancy, recipient decryption, and fee-recipient reconciliation. Transaction 02 should begin only after this record has been reviewed and committed.

## 11. Additional verification assessment

| Check | Current status | Remaining evidence |
|---|---|---|
| Public versus shielded visibility | Partially verified | Recipient-side decryption and complete note reconstruction remain unverified |
| ML-KEM-768 ciphertext evidence | 1,088-byte entries observed; pinned source uses ML-KEM-768 APIs | Establish the exact transaction's generation and decapsulation path |
| AES-GCM payload format | Unresolved discrepancy | Explain 92-byte helper output versus 108-byte calldata entries |
| Corrupted ciphertext rejection | Not performed for this transaction | Keep any separate controlled test clearly separate from historical transaction evidence |
| Browser-side proof generation | Not independently traced | Identify and observe the browser proof-generation path |
| On-chain proof path | Pinned vault source traced; deployed equivalence not established | Verify deployed vault implementation and verifier configuration |
| Relayer and gas behaviour | Partially verified | Reconcile fee accounting and token movements |
| Fee event values | Verified from receipt log | Reconcile treasury recipient and separate `Transfer` log recipient |

These are additional research tasks, not claims that the transaction has already passed each check.

## 12. Updated status

Transaction 01 remains **partially verified**.

The successful receipt, relayer submission, public transfer log, fee event, nested `transferV2` call, proof-receipt structure, and relevant pinned-source validation path have been documented. The 1,088-byte ML-KEM-sized entries and 108-byte sealed payload entries are observed, but their exact cryptographic processing is not established. The 92-byte helper versus 108-byte calldata discrepancy, deployed-vault equivalence, browser-side proof generation, recipient decryption, malformed-ciphertext testing, and complete fee-recipient reconciliation remain outstanding.
