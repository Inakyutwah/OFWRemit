# OFW Remit – Padala

Send money home to the Philippines the easy way, for both the sender and the family receiving it.

An Overseas Filipino Worker (OFW) sends money to a family member's wallet. The money is held safely in a smart contract. The family taps **Claim**, and **the network fee is paid for them**, so they don't need any XLM.

> Status: working prototype on **Stellar testnet**. Not for real funds.

## Why it's different

| | Typical remittance apps | OFW Remit |
|---|---|---|
| Receiver fees | Cash-out or wallet fees | None, the fee is sponsored |
| Receiver needs | Account, KYC, a specific app | Just a wallet |
| If never claimed | Support ticket | Sender can refund after expiry |
| Proof | Private records | Public on-chain receipt |

## How it works

1. **Send:** the sender enters the recipient's wallet address, an amount, and a note (e.g. "Pang-tuition ni Jun").
2. **Held in escrow:** funds sit in a Soroban smart contract with an expiry time.
3. **Claim:** the recipient connects their wallet and taps Claim. The claim is signed by the recipient, and the fee is paid by a sponsor through Velo.
4. **Refund:** if the transfer isn't claimed before it expires, the sender can get the money back.

## Built with

- **Stellar + Soroban** (Rust smart contract: `create`, `claim`, `refund`, `get`)
- **Velo** for gasless fee sponsorship (`@carts1024/velo-sdk`) and the embedded wallet component (connect + sign)
- **Noir wallet** for recipients to approve claims
- **Node.js + Express** backend, plain HTML/CSS/JS frontend
- `@stellar/stellar-sdk`

## Project structure

```
ofw-remit/
├─ contracts/hello-world/     # Soroban escrow contract (Rust) + tests
└─ gasless/                   # Web app + backend
   ├─ server.mjs              # Express server (prepare / submit claim routes)
   ├─ send-routes.mjs         # Send routes (send-prepare / send-submit)
   ├─ public/index.html       # Web UI (Receive + Send tabs)
   ├─ public/incoming.json    # Demo incoming transfers
   ├─ claim-test.mjs          # CLI test: gasless claim
   ├─ chain-check.mjs         # CLI: check who paid the fee on-chain
   ├─ check-status.mjs        # CLI: check a Velo request status
   └─ make-samples.bat        # Creates sample transfers (Windows)
```

## Smart contract

| Function | What it does |
|---|---|
| `create(sender, recipient, token, amount, expires_at)` | Locks funds in escrow, returns a transfer ID |
| `claim(id)` | Recipient receives the funds |
| `refund(id)` | Sender gets funds back after expiry |
| `get(id)` | Reads a transfer (amount, parties, status) |

Contract tests cover: claim pays the recipient, no double claim, no claim after expiry, no refund before expiry, refund after expiry.

Testnet contract: `CBSPKQHJOD74WOS63PW62J6PBVPX6GRAKTSPAFWP2OMORLGXV3LSJKIU`

## Getting started

### Requirements

- Rust + `wasm32v1-none` target (`rustup target add wasm32v1-none`)
- [Stellar CLI](https://developers.stellar.org/docs/tools/cli) v25.2.0 or newer
- Node.js 20+
- A Velo project and gas API key

### 1. Build and test the contract

```bash
cargo test
stellar contract build
```

> Use `stellar contract build`, not plain `cargo build`. The Soroban SDK requires it.

### 2. Deploy to testnet

```bash
stellar keys generate sender --network testnet --fund
stellar contract deploy --wasm target/wasm32v1-none/release/hello_world.wasm --source-account sender --network testnet --alias ofw-remit
```

### 3. Configure the web app

```bash
cd gasless
npm install
```

Create a `.env` file in `gasless/`:

```
VELO_GAS_API_KEY=your_velo_gas_api_key
VELO_GAS_ENV=testnet
VELO_GAS_BASE_URL=https://www.velo-build.dev
CONTRACT_ID=your_deployed_contract_id
```

Use the exact values from your Velo console. Never commit `.env`; it is already in `.gitignore`.

### 4. Run

```bash
node server.mjs
```

Open http://localhost:3000, connect a wallet, and try **Send** and **Receive**.

### Quick test from the command line

```bash
# Create a transfer to a recipient wallet
stellar contract invoke --id ofw-remit --source-account sender --network testnet -- create --sender sender --recipient <RECIPIENT_G_ADDRESS> --token <NATIVE_XLM_CONTRACT_ID> --amount 10000000 --expires_at <UNIX_TIMESTAMP>

# Claim it gaslessly (use the returned transfer ID)
node claim-test.mjs <TRANSFER_ID>
```

Get the native XLM contract ID with:
`stellar contract id asset --asset native --network testnet`

## Security notes

- Testnet only. Do not use real funds or mainnet keys.
- Never commit secret keys or `.env` files.
- The demo exchange rate (PHP per XLM) is a manual input, not a live rate.

## Roadmap

- PHP cash-in / cash-out partners
- Live exchange rates
- Mainnet pilot on one corridor (e.g. UAE → PH)

## Team

[Your team name and members]

## License

[MIT or your choice]
