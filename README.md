🟣 Solia — Escrow-Enforced P2P USDC Marketplace on Solana

Solia is a hybrid peer-to-peer marketplace secured by on-chain escrow using Solana smart contracts.

It enables users to create and match USDC buy or sell offers while enforcing escrow protection directly at the contract level.

USDC is programmatically locked in a Solana smart contract and only released under verified trade conditions.


---

## Judge Quick Links

This repository is the submission-facing repo.

Primary links:
- Submission repo: https://github.com/SoliaNetwork/solia-p2p-escrow
- Smart contract repo: https://github.com/Solia-Network/solia_contracts.git
- App repo: https://github.com/SoliaNetwork/solia_app.git

Notes:
- The smart contract repo above is the main contract development repo.
- The app repo above contains the Solia application implementation.
- See `SUBMISSION_LINKS.md` in this repository for the same links in one judge-facing document.


---

🔒 Core Value Proposition

Solia combines:

On-chain USDC escrow locking

Off-chain settlement rails (Bank / Crypto)

Identity-linked trades

Signature-verified actions

Admin-moderated dispute resolution

Transparent trade lifecycle tracking


This creates a structured, enforceable P2P trading environment.


---

🏗 Smart Contract Deployment

Network: Solana Devnet

Program ID:

J9GcXnuwFQZqpA7rSXSt44Dt4zhtyZ1RQPZdSYfXWkpt

Explorer Link: https://explorer.solana.com/address/J9GcXnuwFQZqpA7rSXSt44Dt4zhtyZ1RQPZdSYfXWkpt?cluster=devnet


---

🔍 Example Devnet Transactions

Completed Trade (Create → Accept → Release):

https://explorer.solana.com/tx/CUuWkpUQnfcx5fdoEV6dEuFtCKXSnevay3Nucs1BRUQa?cluster=devnet

Created Trades:

https://explorer.solana.com/tx/4kmZpkZXwykJcpfFgNUZuiCTA25ybkd6Xv1ztEWzCE46?cluster=devnet

https://explorer.solana.com/tx/3vx45ZrZykNdbfP3PAs8vTbauEPtmhPZHzJsDgBdBBsP?cluster=devnet


---

🧠 How It Works

1. User creates a buy or sell offer


2. A peer accepts the offer


3. Seller’s USDC is locked on-chain via escrow PDA


4. Counterparty completes off-chain settlement


5. Funds are released or escalated through dispute resolution



Escrow enforcement happens at the smart contract level.


---

📁 Repository Structure

programs/p2p/        → Anchor smart contract
tests/               → Contract tests
frontend/            → Wallet-integrated UI
target/idl/          → Generated IDL
Anchor.toml
Cargo.toml


---

🚀 Local Setup

Configure Devnet

solana config set --url https://api.devnet.solana.com

Build & Test Contract

anchor build
anchor test

Run Frontend

cd frontend
npm install
npm run dev


---

🌐 Live Demo

Devnet deployment:

https://p2p.solia.network


---

🔐 Security & Design Notes

Escrow is enforced via Anchor-based Solana program

Deterministic PDAs for escrow accounts

Release-controlled settlement model

Dispute pathway implemented

Signature-verified trade actions


Production moderation infrastructure and backend analytics systems are intentionally excluded from this submission repository.


---

📊 Current Devnet Stats

Total Trades: 4

Avg Release Time: ~8 minutes

Dispute Rate: 0%



---
