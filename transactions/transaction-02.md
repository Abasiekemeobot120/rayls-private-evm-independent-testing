# Transaction 02 — Rayls Sovereign Local Private EVM Transfer

## 1. Objective

Execute and independently inspect a real value-transfer transaction on the Rayls Sovereign local private EVM environment.

The investigation compares transaction visibility, receipt data, block contents, and token balances across Participant A and Participant B.

This is a bounded local experiment. It does not establish the privacy properties of every Rayls deployment or configuration.

## 2. Environment

- Environment: GitHub Codespaces, Linux x86_64
- OS base: Ubuntu 22.04
- Kernel: 6.8.0-1070-azure
- Rayls CLI: v2.1.0
- Rayls CLI commit: `b6d190c`
- Rayls CLI build: `2026-08-21T15:21:49Z`
- Docker: 29.9.2-2
- Docker Compose: v5.6.1
- Node.js: v24.22.2
- npm: 11.19.1
- Foundry Cast: 1.4.0
- Cast commit: `e5d659d4c692a5c815a0961db9f30c5925c08977`

The Rayls CLI information command reported Docker Compose v2. The separately executed Docker Compose command reported v5.6.1.

## 3. Environment initialization

The local environment was initialized using:

`mkdir -p "$HOME/rayls-sovereign-local"`

`cd "$HOME/rayls-sovereign-local"`

`"$HOME/.local/bin/rayls" init --full --members 2 --no-blockscout --public-chain local`

The CLI warned that the demonstration stack uses well-known development credentials that may be identical across installations. These credentials are for testing and demonstrations, not production.

The older `$HOME/rayls-sovereign-experiment` environment was stopped using `docker compose down`. No volume deletion was performed.

## 4. Services and runtime

The Compose environment included:

- Two privacy nodes and their initialization services
- Private Network Hub
- Proofs API
- Local public chain
- Contracts
- PostgreSQL
- NATS
- Two relayers and two public relayers
- Two KOS services
- Governance API, listener, and flagger
- Audit Explorer
- Certificate initialization

The core privacy nodes, Private Network Hub, Proofs API, public chain, contracts, PostgreSQL, and NATS were observed running. The Governance API, Governance Listener, and Governance Flagger were observed restarting during inspection.

Therefore, the entire stack is not described as fully healthy.

### Container image identification

Observed image identifiers included:

- Privacy/Axyl: `375b0f88a3bd`
- Private Network Hub: `a5c725388047`
- Contracts: `2d11c35434cb`
- Proofs API: `794e6742ac61`
- Relayer: `5dce19f7ee2b`
- Public Relayer: `cffacd4e5f6f`
- KOS: `52734b37fa92`
- Audit Explorer: `115a157b7b2d`
- Governance API: `07a2d4484be2`
- Governance Listener: `b855e0444f45`
- Governance Flagger: `4a931ab33c06`
- NATS: `c534333e5589`
- PostgreSQL: `0321e2252ebf`
- Certificate initialization: `d9e853e87e55`

Most Rayls images used the `latest` tag at the time of inspection. The image identifiers above help identify the observed local images.

## 5. RPC endpoints and chain identities

| Network endpoint | RPC URL | Chain ID |
|---|---|---:|
| Participant A | `http://127.0.0.1:8545` | 12345 (`0x3039`) |
| Participant B | `http://127.0.0.1:8546` | 12346 (`0x303a`) |
| Private Network Hub | `http://127.0.0.1:3445` | 1337 (`0x539`) |
| Local public chain | `http://127.0.0.1:8845` | 7331 (`0x1ca3`) |

The internal Compose RPC endpoints used for participant comparisons were `http://pl-a:8545` and `http://pl-b:8546`.

An `eth_accounts` query returned an empty array on the inspected endpoints. The transaction was instead signed from within the contracts container using its configured development signing environment. The private key is intentionally not reproduced here.

## 6. Transaction construction and submission

A native-value transaction was submitted from the contracts container to Participant A using Foundry Cast.

The command was:

`cast send --rpc-url http://pl-a:8545 --private-key "$PRIVATE_KEY_SYSTEM" --legacy --gas-price 1gwei --value 1wei 0x000000000000000000000000000000000000dEaD`

The zero-gas-price attempt was rejected because the transaction's maximum fee was below the block base fee. The successful submission used a legacy transaction with a gas price of 1 gwei.

The recipient was the conventional dead address. The transaction was a real submission to the local chain, not a simulated call.

## 7. Transaction result

| Field | Observed value |
|---|---|
| Transaction hash | `0xbcbee65e4cb19925a9d91d832c0a226924e8530018985e99a6f904006e125a29` |
| Status | Success (`0x1`) |
| Block number | 6258 (`0x1872`) |
| Block hash | `0x57710da941cc205f9974ab5250a84159cc1231e031a34da38a766520aa621e70` |
| Sender | `0xf39Fd6e51aad88F6F4ce6aB8827279cffFb92266` |
| Recipient | `0x000000000000000000000000000000000000dEaD` |
| Transaction value | 1 wei |
| Nonce | 177 (`0xb1`) |
| Gas limit | 21,000 |
| Gas used | 21,000 |
| Effective gas price | 1 gwei |
| Transaction type | 0 |
| Transaction index | 0 |
| Input | `0x` |
| Contract creation address | null |

The receipt contained one log from address `0x0000000000000000000000000000000000000400`.

The log's topic 0 was:

`0xddf252ad1be2c89b69c2b068fc378daa952ba7f163c4a11628f55a4df523b3ef`

This is the standard ERC-20 `Transfer` event signature. Its indexed addresses identified the sender and dead-address recipient. The event data represented one base unit.

## 8. Token metadata and balance evidence

Calls to the token address returned:

| Metadata | Result |
|---|---|
| Name | USD Rayls |
| Symbol | USDr |
| Decimals | 18 |

Historical balance queries on Participant A showed:

| Account | Block 6257 | Block 6258 |
|---|---:|---:|
| Sender | 1000000000000000000000000000 | 999999999999999999999999999 |
| Recipient | 0 | 1 |

With 18 decimals, the sender's balance decreased by one base unit and the recipient's balance increased by one base unit.

That movement equals `0.000000000000000001 USDr`.

The transaction envelope's native value was also 1 wei. These are distinct fields and should not be conflated: the observed USDr balance movement is established by the token balance queries and Transfer log.

## 9. Participant A and Participant B comparison

The transaction hash was queried against both participant RPC endpoints.

| Observation | Participant A | Participant B |
|---|---|---|
| Transaction lookup | Found | Null |
| Receipt lookup | Found | Null |
| Receipt status | `0x1` | Not available |
| Block 6258 hash | `0x57710da941cc205f9974ab5250a84159cc1231e031a34da38a766520aa621e70` | `0x8247f5cf244d69270099c4efea9af8f3d7136e3b839f49ded94eabbef680fdd4` |
| Block gas used | `0x5208` | `0x0` |
| Transactions in block | Transaction at index 0 | Empty transaction array |

At the time of the later comparison, Participant A's latest block was 6406 and Participant B's latest block was 6395.

The same-height block hashes differed, and the transaction was retrievable from A but not B through the queried RPC methods.

The participants also reported different chain IDs. These observations support the conclusion that the endpoints expose distinct chain contexts and that this transaction was not visible through the queried Participant B transaction and receipt lookups.

## 10. Findings

1. A real transaction was successfully submitted to Participant A.
2. Participant A returned a successful receipt and a block containing the transaction.
3. The receipt included a USDr Transfer event.
4. Historical balance queries showed a one-base-unit USDr decrease for the sender and increase for the recipient.
5. The transaction and receipt were not returned by the queried Participant B RPC endpoint.
6. Participant A and Participant B returned different block hashes at the compared block height.

## 11. Limitations and claim boundaries

- This was one transaction in one local demonstration environment.
- The experiment does not establish the visibility of every transaction type or every participant role.
- A null transaction lookup and null receipt on Participant B establish only what those queried RPC methods returned during this test. They do not prove that no other service, privileged operator, or infrastructure component could access the transaction.
- Different chain IDs, block hashes, and block contents demonstrate distinct observed chain contexts, but do not independently establish the cryptographic or architectural mechanism responsible for transaction isolation.
- The experiment does not prove confidentiality against administrators, validators, operators, or other privileged infrastructure.
- No claim is made that all Rayls deployments have identical configuration or privacy behaviour.
- The development environment uses demonstration credentials and must not be treated as production infrastructure.
- The transaction's native value and the USDr token movement are separate observations. No unverified explanation of the relationship between them is asserted.

## 12. Conclusion

In this local Rayls Sovereign experiment, a transaction submitted to Participant A was confirmed in A's chain history, and the corresponding transaction and receipt were not returned by the queried Participant B RPC endpoint. The compared participant blocks also differed.

The evidence demonstrates participant-specific transaction visibility through the tested RPC interfaces in this particular environment. It does not, by itself, establish complete confidentiality or prove that privileged infrastructure cannot access the transaction.
