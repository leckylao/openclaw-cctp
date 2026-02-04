# OpenClaw CCTP Skill 🌉

**Cross-Chain Transfer Protocol (CCTP) integration for OpenClaw agents.**

This skill allows OpenClaw agents to autonomously bridge USDC between supported chains (Ethereum, Base, Arbitrum, Optimism, Avalanche, Polygon) using Circle's CCTP infrastructure.

It abstracts the complexity of `depositForBurn`, message attestation polling (via Iris API), and `mintAndWithdraw` into a single, semantic command.

## Features

- 💸 **Single-Command Bridging:** `cctp transfer --amount 100 --from ethereum --to base`
- 🤖 **Agent-First Design:** JSON output mode for easy parsing by LLMs.
- 🔄 **Autonomous Polling:** Handles the "wait for attestation" gap automatically.
- 🔐 **Secure Signing:** Uses local private keys (via `cast` or standard EVM wallets) — no custodial middleman.

## Usage

**Transfer USDC:**
```bash
scripts/cctp.sh transfer --amount 50 --from ethereum --to base
```

**Check Status:**
```bash
scripts/cctp.sh status --tx 0x123...
```

## Setup

1. Clone this repo into your OpenClaw skills directory:
   ```bash
   cd ~/.openclaw/skills
   git clone https://github.com/leckylao/openclaw-cctp.git cctp
   ```
2. Configure your environment variables (in `.env` or OpenClaw config):
   - `PRIVATE_KEY`: Your EVM private key (for signing transactions)
   - `ETH_RPC_URL`: Mainnet RPC
   - `BASE_RPC_URL`: Base RPC

## Project Structure

- `SKILL.md`: OpenClaw skill definition and metadata.
- `scripts/cctp.sh`: Main logic script.
- `scripts/config.json`: Contract addresses (TokenMessenger, USDC) for all supported domains.

## License

MIT
