# Stellar PayLink

> Instant crypto payment links for SEA freelancers — no bank, no delays, no fees.

---

## The Problem

Freelance designers, developers, and creatives in the Philippines, Indonesia, and Vietnam regularly lose **2–6% of their income** to international wire transfer fees ($10–$30 per transaction) and wait **2–5 business days** for payments to settle — sometimes longer when correspondent banks are involved. This directly hurts cash flow for people earning $300–$1,500/month.

---

## The Solution

Stellar PayLink lets a freelancer generate a shareable payment link tied to a specific invoice amount. The client clicks the link, hits **Pay Now**, and the funds arrive in the freelancer's Stellar wallet in under 5 seconds — at less than $0.01 in fees.

No bank account required. No wire transfer paperwork. No waiting.

---

## How It Works

1. **Freelancer** creates a payment link with an invoice ID, amount (USDC or XLM), and their wallet address
2. **Client** opens the link in their browser and clicks Pay Now
3. **Soroban contract** validates the payment ID, checks it hasn't already been paid, and executes the token transfer
4. **Freelancer** receives funds instantly and sees confirmation in their dashboard

---

## Stellar Features Used

| Feature                 | Why                                                                       |
| ----------------------- | ------------------------------------------------------------------------- |
| Soroban smart contracts | Payment creation, idempotency enforcement, state tracking, event emission |
| USDC transfers          | Stablecoin settlement — no FX volatility risk for the freelancer          |
| XLM transfers           | Fallback payment option; covers transaction fees                          |
| Trustlines              | Required for client wallet to receive USDC                                |

---

## Target Users

**Freelancers** — Filipino, Indonesian, and Vietnamese independents aged 22–35, working with foreign clients via Upwork, Fiverr, or direct contracts

**Clients** — International buyers (US, EU, AU) who want a simple "click to pay" experience without wire transfer overhead

---

## Smart Contract Functions

```rust
create_payment(id, creator, amount, token)  // Freelancer creates the invoice on-chain
pay(id, payer)                              // Client pays the invoice
is_paid(id)                                 // Check payment status
```

---

## Prerequisites

- Rust (stable, 2021 edition)
- Soroban CLI v20+
- Node.js 18+ (for the web frontend)
- Funded Stellar testnet account

---

## Build & Test

```bash
# Build the contract
soroban contract build

# Run tests
cargo test
```

## Deploy to Testnet

```bash
soroban contract deploy \
  --wasm target/wasm32-unknown-unknown/release/stellar_paylink.wasm \
  --source <YOUR_SECRET_KEY> \
  --network testnet
```

---

## Sample Usage

```bash
# Freelancer creates a payment link
soroban contract invoke \
  --id <CONTRACT_ID> --source <FREELANCER_KEY> --network testnet \
  -- create_payment \
  --id 1001 --creator GFREELANCER123... --amount 5000000 --token <USDC_ADDRESS>

# Client pays it
soroban contract invoke \
  --id <CONTRACT_ID> --source <CLIENT_KEY> --network testnet \
  -- pay --id 1001 --payer GCLIENT456...

# Check status
soroban contract invoke \
  --id <CONTRACT_ID> --network testnet \
  -- is_paid --id 1001
```

---

## Project Timeline

| Day | Milestone                                      |
| --- | ---------------------------------------------- |
| 1   | Contract written and all tests passing         |
| 2   | Testnet deploy + CLI smoke test                |
| 3   | Web UI — payment link generator + pay page     |
| 4   | Freighter wallet integration + balance display |
| 5   | End-to-end demo rehearsal + polish             |

---

## Development Status

- Soroban contract: `contracts/hello-world` builds to WASM; no breaking issues observed in local compile.
- Deployment: manual via Stellar CLI; automation not wired yet.
- Frontend: scaffold present under `frontend/`; wiring to contract still in progress.

## Quick CLI Flow (testnet)

```bash
# Once per machine
rustup target add wasm32-unknown-unknown

# Build contract to WASM
cargo build --target wasm32-unknown-unknown --release

# Create and fund a dev key (testnet)
stellar keys generate gil --overwrite --fund -n testnet

# Deploy the contract
stellar contract deploy \
  --wasm target/wasm32v1-none/release/hello_world.wasm \
  --source gil \
  --network testnet
```

Notes: run the commands from the repo root; adjust the WASM path if your toolchain outputs to `target/wasm32-unknown-unknown`. Keep the `gil` key funded on testnet for subsequent deploys.

---

## References

- [Stellar Bootcamp 2026](https://github.com/armlynobinguar/Stellar-Bootcamp-2026)
- [Community Treasury (full-stack example)](https://github.com/armlynobinguar/community-treasury)

---

## License

MIT
