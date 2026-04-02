# Yellow Belt Live Poll

A Stellar Yellow Belt submission project built in `C:\Users\KEREM\Documents\stellar\yellow_belt`.

This app is designed to satisfy the Level 2 goals with a compact but meaningful dApp:

- multi-wallet support with `StellarWalletsKit`
- a Soroban smart contract deployed on testnet
- frontend contract read and write calls
- transaction status tracking for pending, success, and failure
- real-time event synchronization from Soroban RPC
- explicit error handling for:
  - wallet not found
  - rejected wallet request
  - insufficient balance

## Project Idea

This project is a `Live Poll` for Yellow Belt.

Users connect one of the supported wallets, choose a poll option, submit a real Soroban contract call, and then watch the vote totals and recent contract events update in the UI.

## Supported Wallets

- `Freighter`
- `xBull`

## Tech Stack

- `Next.js 16`
- `TypeScript`
- `Tailwind CSS 4`
- `@creit.tech/stellar-wallets-kit`
- `@stellar/stellar-sdk`
- `Soroban SDK` for the Rust contract

## Local Setup

1. Open this folder:

```bash
cd C:\Users\KEREM\Documents\stellar\yellow_belt
```

2. Install dependencies:

```bash
npm install
```

3. Create your environment file:

```bash
copy .env.example .env.local
```

4. Add your deployed contract ID inside `.env.local`.

5. Start the app:

```bash
npm run dev
```

6. Open `https://localhost:3000`.

## Environment Variables

```env
NEXT_PUBLIC_STELLAR_RPC_URL=https://soroban-testnet.stellar.org
NEXT_PUBLIC_HORIZON_URL=https://horizon-testnet.stellar.org
NEXT_PUBLIC_NETWORK_PASSPHRASE=Test SDF Network ; September 2015
NEXT_PUBLIC_CONTRACT_ID=
```

## Smart Contract

The contract source lives in [contract/src/lib.rs](./contract/src/lib.rs).

It exposes:

- `vote(voter, option)`
- `get_freighter_votes()`
- `get_xbull_votes()`

Each vote publishes a contract event so the frontend can refresh the event feed.

## Deploy Contract To Testnet

These commands follow the Stellar CLI contract lifecycle flow for testnet deployment.

1. Select testnet:

```bash
stellar network use testnet
```

2. Create a key:

```bash
stellar keys generate yellowbelt -q
```

3. Fund it:

```bash
stellar keys fund yellowbelt
```

4. Build the contract from the `contract` folder:

```bash
cd contract
stellar contract build
```

5. Deploy the generated wasm:

```bash
stellar keys use yellowbelt
stellar contract deploy --wasm target\wasm32v1-none\release\yellow_belt_poll.wasm --alias yellowbeltpoll
```

6. Copy the resulting contract ID into `.env.local` as `NEXT_PUBLIC_CONTRACT_ID`.

## How To Test The Yellow Belt Flow

1. Open the app on localhost.
2. Pick `Freighter` or `xBull`.
3. Connect the selected wallet.
4. Confirm your testnet wallet address and XLM balance appear in the UI.
5. Vote for one of the poll options.
6. Approve the transaction in the wallet.
7. Confirm the transaction status changes to `pending` and then `success` or `error`.
8. Confirm the vote totals update.
9. Confirm the recent event feed updates after the contract call.

## Submission Checklist

- Public GitHub repository
- README with setup instructions
- Minimum 2+ meaningful commits
- Wallet options screenshot
- Deployed contract address
- Transaction hash of a contract call
- Optional live demo link

## Required README Details Before Submission

Replace the placeholders below before submitting:

- `Live demo link:` TODO
- `Deployed contract address:` CAESJO4OW7Y57JR2Z4RHP4CXVYTKCYTDNEZ465DNXZW4UUASNQLWJXZZ
- `Contract call transaction hash:` 5e79446a6915015286c7aceab6a194b2805922f5055db2d215a7b8f1b4d9727e

## Screenshots

Save your final screenshots under `public/screenshots/`:

- `wallet-options.png`
- `contract-success.png`
- `event-sync.png`

### Wallet Options Available

![Wallet options](./public/screenshots/wallet-options.png)

### Successful Contract Call

![Contract success](./public/screenshots/contract-success.png)

### Real-Time Event Sync

![Event sync](./public/screenshots/event-sync.png)

## Meaningful Commit Plan

Suggested commit sequence:

1. `scaffold yellow belt app with multi-wallet layout`
2. `add soroban poll contract and frontend contract calls`
3. `add event feed, tx status, and submission README`

## Useful Links

- [Stellar Developers](https://developers.stellar.org/)
- [Stellar Wallets Kit](https://github.com/Creit-Tech/Stellar-Wallets-Kit)
- [Soroban Contract Events](https://developers.stellar.org/docs/learn/fundamentals/contract-development/events)
- [Contract Lifecycle](https://developers.stellar.org/docs/tools/cli/cookbook/contract-lifecycle)
