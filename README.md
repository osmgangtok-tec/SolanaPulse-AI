# SolanaPulse AI — Grounded Solana Long-Tail Due-Diligence & Swap Guard Agent

**Built for Superteam Earn × CoinGecko Long Tail Hackathon — Track: AI Agents**

SolanaPulse AI is an autonomous, data-grounded research and trade-protection copilot for the Solana ecosystem. Every price, volume, market-cap turnover ratio, and ATH drawdown figure is fetched live from CoinGecko's API and linked directly to its underlying CoinGecko asset page—eliminating fabricated numbers.

## Live Demo
- **Deployed App:** https://solanapulseai.vercel.app/)
## How CoinGecko API is Used
- **Live Solana Ecosystem Market Feed (`/api/v3/coins/markets?vs_currency=usd&category=solana-ecosystem`):** Streams real-time prices, 24-hour percentage changes, 24-hour trading volume, market capitalization, and All-Time High (ATH) drawdown metrics for Solana ecosystem assets.
- **Grounded Due-Diligence Memos & Swap-Quote Guard:** Compares proposed DEX swap execution prices against CoinGecko's live market reference price and flags/blocks trades exceeding a 2.0% deviation threshold.
- **Attribution:** Powered by [CoinGecko API](https://coingecko.com), with direct asset attribution links on every row and generated memo.

## How Solana is Used
- **Live Solana RPC Telemetry (`getSlot` & `getBalance`):** Queries live Solana Devnet/Mainnet RPC state directly from the browser.
- **Non-Custodial Solana Wallet Integration:** Connects directly to Phantom, Solflare, or MetaMask's built-in Solana wallet (`window.solana` / `window.phantom.solana`) to verify user wallet balances and enforce pre-trade swap guardrails.

## Local Setup & Running
1. Clone the repository: `git clone https://github.com`
2. Copy `.env.example` to `.env` (optional—public CoinGecko `/api/v3` endpoints work immediately without a key).
3. Open `index.html` in any modern browser or deploy directly via Vercel.

## Screenshots
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/84f12270-39cc-4992-9ec0-38f65a116d6f" />
