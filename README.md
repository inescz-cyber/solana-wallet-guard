# Solana Wallet Guard

An AI-agent style guard for Solana long-tail tokens: before you buy, swap, or
trust a wallet, the agent gathers live evidence and returns a grounded
**ALLOW / WARN / BLOCK** verdict with reasons. Every number is traceable to a
CoinGecko API call or a Solana RPC call — nothing is invented.

Built during the CoinGecko × Superteam **Long Tail** hackathon (AI Agents track).

## Run it (judges: 1 minute, no install)

Python 3 standard library only — no dependencies.

```bash
cp .env.example .env   # optional: add a free CoinGecko Demo key
python3 app.py         # http://127.0.0.1:8787
```

Or CLI:

```bash
python3 app.py token  <MINT_ADDRESS> [intended_usd]
python3 app.py wallet <WALLET_ADDRESS>
```

Without a key it uses CoinGecko's keyless public API (low shared limit).
A free Demo key ($0, no credit card) raises the limit; an Analyst/Pro key
works too via `COINGECKO_PLAN=pro`.

## How CoinGecko API is used

- `/onchain/simple/networks/solana/token_price/{addresses}` — prices every
  SPL / Token-2022 holding in a wallet (batched, Demo-safe).
- `/onchain/networks/solana/tokens/{address}/info` — name, symbol, GT Score,
  GT Verified status.
- `/onchain/networks/solana/tokens/{address}?include=top_pools` — price and
  top-pool liquidity used to size exit risk vs the intended trade.

CoinGecko data is the core of both tools: pricing, liquidity, and token
identity all come from it. Data attributed in the UI ("Data by CoinGecko").

## How Solana is used

Direct Solana mainnet JSON-RPC (no wallet connection, read-only, no signing).
Public endpoints rate-limit heavy calls, so the client falls through
`api.mainnet-beta.solana.com` → `api.mainnet.solana.com` →
`solana-rpc.publicnode.com` on 403/429 (override with `SOLANA_RPC_URL`):

- `getBalance` + `getTokenAccountsByOwner` (SPL Token **and** Token-2022
  programs) — real wallet holdings, frozen accounts, active delegates.
- `getAccountInfo` (jsonParsed) — live mint/freeze authority on the mint.
- `getTokenSupply` + `getTokenLargestAccounts` — top-10 holder concentration.

## The agent's own judgement

The risk score and ALLOW/WARN/BLOCK verdict are computed by this project from
the evidence above; they are not CoinGecko fields. Rules: live mint/freeze authority +30 each for unverified tokens (+5 each when GT Verified issuer-controlled, e.g. USDC), top-pool liquidity < $10k +30 (thin vs trade
size +15), top-10 accounts > 50% of supply +20, not GT Verified +10.
BLOCK ≥ 50, WARN ≥ 20.

## Screenshots

![Token guard USDC](screenshots/token-guard-usdc.png)

![Wallet brief](screenshots/wallet-brief.png)

![Token guard WARN](screenshots/token-guard-warn.png)

Screenshots are from live runs on 13 Dec 2026 (CoinGecko Demo key +
Solana mainnet RPC); numbers will differ when you run it. Raw JSON of
those runs is in `demo-data/`.

## Safety

Read-only. Never signs, never moves funds, never asks for a private key.
API keys live only in `.env` (git-ignored), never committed.
