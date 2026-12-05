# Transaction 01 Investigation — Session Checkpoint

## Repository
- Repository: rayls-private-evm-independent-testing
- Branch: main
- Previous pushed evidence commit: 4b3b77c
- Current investigation: Transaction 01 only
- Transaction 02: NOT STARTED

## Transaction 01
- Hash: 0x97e7f9961ae305982547e13efae72ce68a30e3a6ce140916ed404c5f8895c2aa
- Target: 0x57029f958917C80Db8cce0ab02d380fE9778b6c3
- Method: relay()
- Selector: 0x28fbd055
- Calldata size: 5,572 bytes
- Block: 26,916,310
- Status: Success
- Relayer: 0xa5f0C684EB49866a9f62f901Cd85f98a19DA0Ac8

## Contract verification
- Contract name: EnygmaRelay
- Explorer reports verified exact-match source.
- Compiler: Solidity 0.8.28
- EVM: Cancun
- Optimization: enabled, 200 runs
- Verified: November 27, 2026
- Verified ABI contains relay(calls, fee, price, priceSignature).
- Transaction selector matches relay() ABI.
- Current runtime bytecode: 7,926 bytes.
- Selector dispatcher comparison found at bytecode offset 0x87.
- Dispatcher destination: 0x0103, confirmed JUMPDEST.
- Historical contract state is pruned on the RPC; historical bytecode comparison remains unavailable.

## Confirmed transaction evidence
- Receipt status: 0x1.
- Gas used: 1,513,984.
- Effective gas price: 48 Gwei.
- Gas limit: 1,854,416.
- Public RLS transfer log: 11.52 RLS to Jerome.
- FeeSettled event:
  - amount: 88.32 RLS
  - relayerPart: 0.30 RLS
  - treasuryPart: 11.52 RLS
- Chain gas fee reported separately: 0.072671232 USDr.
- Do not conflate application fee and chain gas fee.

## Source-level findings
- Verified EnygmaRelay source checks relayer authorization and the signed rate, executes permitted target calls, and performs fee settlement.
- The relay emits FeeSettled with amount 88.32 RLS, relayerPart 0.30 RLS, and treasuryPart 11.52 RLS.
- A separate 11.52 RLS Transfer log names Jerome as recipient. The matching amounts do not establish that this transfer is the treasury movement or identify the treasury recipient.
- Pinned Enygma source at commit 8f03f58cf6e58e882736a4088f958f8fbb993a0a traces transferV2 through receipt checks, proof verification, ciphertext-hash validation, input nullification, and output commitment insertion.
- The observed one-input, three-output, 10-element statement shape maps in that source to the relayer-fee circuit, VK slot 3; ciphertext hash is at statement offset 9.
- The pinned vault source has not been byte-for-byte matched to the deployed nested target. Treat these as source-level findings, not proof of deployed implementation identity.

## Environment
- eth_abi: not installed.
- web3: not installed.
- eth_utils: not installed.
- No packages installed during this investigation.
- Continue with Python standard library unless a dependency is explicitly approved.

## Calldata investigation — completed
- Transaction calldata was retrieved using eth_getTransactionByHash.
- Permanent copy: evidence/transaction-01-calldata.txt.
- Outer selector: 0x28fbd055 (relay); one nested call targets 0x97b5d78dbe06d8c8c843f87b5aa2d8587b890795.
- Nested selector: 0xaacd552c (transferV2); nested calldata length: 4,900 bytes.
- ProofReceipt contains eight 32-byte proof words, a 10-element public statement, one input, and three outputs.
- ciphertextI has three 1,088-byte entries; ciphertextII has three 108-byte entries.
- 1,088 bytes matches the ML-KEM-768 ciphertext size, but length alone does not prove generation or successful decapsulation.
- In the pinned Go source, EncryptPayload produces 92 bytes (12-byte nonce, 64-byte plaintext, 16-byte GCM tag), and inspected payment-prover call sites assign that output directly to EncTxData.
- The transaction's 108-byte ciphertextII entries are therefore not explained by those inspected call sites. The relayer validator accepts non-empty sealed payloads up to a maximum and does not require 108 bytes. The discrepancy remains unresolved.

## Outstanding Transaction 01 investigation
1. Establish whether the pinned vault source corresponds to the deployed nested target and verify the deployed verifier configuration.
2. Resolve the 92-byte EncryptPayload output versus the 108-byte ciphertextII entries, if further applicable source or build evidence is available.
3. Trace browser-side proof generation; the inspected Go proof client does not establish browser-side generation.
4. Investigate recipient-side decryption and note reconstruction; the recipient's decrypted note and exact 20 RLS receipt are not independently established.
5. Keep any controlled corrupted-ciphertext tests separate from evidence about this historical transaction.
6. Reconcile fee accounting, treasury recipient identity, and the separate 11.52 RLS Transfer log.
7. Review and commit the Transaction 01 report and updated checkpoint before starting Transaction 02.

## Methodology
- One command at a time.
- No unnecessary package installation, deployment, reset or broad scans.
- Preserve exact transaction hashes, addresses and values.
- Distinguish RPC evidence, verified source, local test results and unresolved claims.
- Do not claim cryptographic verification merely because the transaction succeeded.
