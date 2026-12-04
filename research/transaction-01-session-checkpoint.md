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
- EnygmaRelay.relay() checks authorized relayer and signed rate.
- It validates fee-note details when applicable.
- It executes permitted target calls and reverts if a call fails.
- _settle() checks minimum fee and transfers treasury commission.
- _checkNote() reconstructs the expected fee-note commitment.
- Actual vault proof-verification path has not yet been independently traced for this transaction.

## Environment
- eth_abi: not installed.
- web3: not installed.
- eth_utils: not installed.
- No packages installed during this investigation.
- Continue with Python standard library unless a dependency is explicitly approved.

## Exact stopping point
- Transaction calldata retrieved successfully using eth_getTransactionByHash.
- Saved originally at /tmp/tx01_input.txt.
- Permanent copy: evidence/transaction-01-calldata.txt.
- Next task: decode the four top-level ABI argument offsets from the calldata:
  calls, fee, price, priceSignature.
- The last proposed decoding command has NOT yet been executed.

## Outstanding Transaction 01 investigation
1. Decode actual relay calldata and nested calls.
2. Identify the vault called and inspect its proof-verification implementation.
3. Trace the actual proof receipt and on-chain acceptance evidence.
4. Trace the browser-side proof-generation path where source permits.
5. Investigate ML-KEM-768 and AES-256-GCM implementation and applicability to this transaction.
6. Record the controlled corrupted-ciphertext test accurately, distinguishing local tests from historical transaction evidence.
7. Reconcile fee accounting and token transfers.
8. Close Transaction 01 with explicit evidence boundaries before starting Transaction 02.

## Methodology
- One command at a time.
- No unnecessary package installation, deployment, reset or broad scans.
- Preserve exact transaction hashes, addresses and values.
- Distinguish RPC evidence, verified source, local test results and unresolved claims.
- Do not claim cryptographic verification merely because the transaction succeeded.
