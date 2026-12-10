# PumpFun Claims Bot

<p align="center">
  <img src="docs/banner.svg" alt="PumpFun Claims Bot: Solana on-chain events, enrichment pipeline, Telegram channel cards" width="860"/>
</p>

pumpfun-claims-bot is a TypeScript Telegram channel bot and Model Context Protocol (MCP) server for [Pump.fun](https://pump.fun) on Solana. It watches the Pump.fun fee program for GitHub social fee claims (and, optionally, token graduations), enriches each event with GitHub, X and Pump.fun data, scores it, and posts a card to a Telegram channel. The same package exposes nine read-only MCP tools (token info, holders, trades, bundles, creator profiles, claim history) to Claude, Cursor and other MCP clients. It is read-only: it never signs or sends a Solana transaction.

**Use it from an AI assistant** (no clone, no API key):

```bash
npx pumpfun-claims-bot
```

```json
{
  "mcpServers": {
    "pumpfun": { "command": "npx", "args": ["pumpfun-claims-bot"] }
  }
}
```

**Run your own Telegram feed** (needs a bot token from [@BotFather](https://t.me/BotFather) and a channel where the bot is an admin):

```bash
git clone https://github.com/nirholas/pumpfun-claims-bot.git
cd pumpfun-claims-bot && npm install
cp .env.example .env   # set TELEGRAM_BOT_TOKEN and CHANNEL_ID
npm run build && npm start
```

[Live channel](https://t.me/pumpfunclaims) · [Docs site](https://nirholas.github.io/pumpfun-claims-bot/) · [MCP server](#mcp-server) · [FAQ](#faq) · [Deploy guide](docs/railway-github-claims.md) · [Contributing](CONTRIBUTING.md)

---

> **Looking for interactive monitoring?** The [telegram-bot](https://github.com/nirholas/telegram-bot) supports watch management, group chats, REST API, SSE streaming, and webhooks. Use this channel-bot for simple broadcast-only channels.

## Related Source

[**Pump.fun GitHub Claims, `nirholas/pumpfun-github-claims`**](https://github.com/nirholas/pumpfun-github-claims)
is a focused companion repository for the [@pumpfunclaims](https://t.me/pumpfunclaims)
feed. It provides standalone bot source and documentation for first reward
claims per GitHub developer and coin, with previous claimed coins as context.
Its [implementation status](https://github.com/nirholas/pumpfun-github-claims/blob/main/docs/implementation-status.md)
tracks the remaining coin-attribution work. This repository offers the broader
toolkit, including web dashboards, an MCP server, credibility scoring and
developer reputation tracking. Both repositories remain available as sources.

## What a GitHub claim actually proves

A claim card starts with a real on-chain withdrawal from a Pump.fun GitHub
social-fee account. That is useful evidence, but it is not automatically proof
that the GitHub user created, owns, or endorses a coin. Token metadata is
user-supplied, lookalike accounts exist, and one social-fee account can be
shared by several coins.

| Label | Meaning |
|---|---|
| **Verified GitHub Fee Claim** | Claiming GitHub user exactly matches the owner of the repository linked in token metadata. |
| **Creator-Wallet GitHub Fee Claim** | Recipient wallet also created the token, but repository ownership was not established. |
| **Identity Mismatch** | Claiming username differs from the linked repository owner; treat lookalikes as a red flag. |
| **Unverified** | Withdrawal is real, but the GitHub-to-coin relationship is not proven. |
| **Unresolved Pooled** | The fee account maps to multiple coins, so no primary CA or per-coin amount is selected. |

“First-ever” refers to the GitHub fee account, not necessarily the displayed
coin. Trade buttons are shown only for verified repository or creator-wallet
relationships. The feed is discovery evidence, never an endorsement.

## Features

### Feed Types

| Feed | Description | Toggle |
|------|-------------|--------|
| **GitHub Social Fee Claims** | GitHub devs claiming PumpFun social fee PDA rewards | `FEED_CLAIMS` |
| **Token Graduations** | Tokens graduating from bonding curve to PumpAMM | `FEED_GRADUATIONS` |

### Claim Intelligence

Every GitHub social fee claim card includes:

| Feature | Description |
|---------|-------------|
| **🟢 Credibility Score** | Deterministic 0-100 verdict (Strong/Moderate/Caution/High Risk) synthesised from every trust signal, with a transparent ±factor breakdown |
| **📊 Dev Track Record** | Persistent per-developer reputation, a repeat dev's prior tokens and their average credibility, so a serial fee-farmer whose newest coin looks clean is exposed on sight |
| **🚨 First-Time Alert** | `🚨🚨🚨 FIRST TIME CLAIM` banner when a GitHub user claims for the first time ever |
| **⚠️ Fake Claim Detection** | Detects when `claim_social_fee_pda` instruction is called but no fees are actually paid out |
| **📊 Claim Counter** | Sequential claim number tracked persistently across restarts |
| **💹 Lifetime SOL** | Total SOL claimed from the PDA over all time |
| **👤 GitHub Profile** | Username, bio, repos, followers, account age, location, blog |
| **𝕏 Social Links** | Twitter/X profile with follower counts (from GitHub profile) |
| **🏅 Influencer Badge** | Tier-based badge for high-follower GitHub/X accounts |
| **📈 Token Intel** | Graduated/bonding curve status, curve progress %, created age, reply count |
| **🔗 Token Socials** | Twitter, Telegram, website links from token metadata |
| **🏷️ Token Flags** | NSFW, banned, cashback status indicators |
| **⚠️ Trust Signals** | Warnings for new GitHub accounts (< 30 days), zero repos, fake claims |
| **🔗 Trading Links** | Axiom, GMGN, Padre links with affiliate codes |
| **️ Token Image** | Token image or GitHub avatar as photo card |

### Graduation Cards

Rich graduation cards include creator profile, top holders analysis, 24h trading volume, dev wallet activity, pool liquidity, and bundle detection.

### Influencer Tier System

Combines GitHub and X/Twitter follower data to classify claimers:

| Tier | Badge | X Followers | GitHub Followers |
|------|-------|-------------|------------------|
| **Mega** | 🔥🔥 MEGA INFLUENCER | ≥ 100K | ≥ 10K |
| **Influencer** | 🔥 Influencer | ≥ 10K | ≥ 1K |
| **Notable** | ⭐ Notable | ≥ 1K | ≥ 100 |

Either threshold triggers the tier, a user with 50K X followers and 50 GitHub followers still qualifies as **Influencer**.

### Credibility Score & Dev Track Record

Every claim card leads with a **deterministic 0-100 credibility verdict** synthesised from the trust signals the bot already gathers, plus the claiming dev's **persistent track record** across prior tokens.

The score is deterministic and transparent, same inputs always produce the same number, no model call, and every point is attributed to a named factor shown under the headline:

| Tier | Badge | Score |
|------|-------|-------|
| **Strong** | 🟢 | 75-100 |
| **Moderate** | 🟡 | 55-74 |
| **Caution** | 🟠 | 35-54 |
| **High Risk** | 🔴 | 0-34 |

Scoring starts at a neutral **50** and adjusts by weighted factors: claim verification (`+22`, or `-20` on a GitHub-owner mismatch), account age (`+14` for 5y+ down to `-18` for < 30 days), public repos, followers, starred non-fork repo, copycats (`-10`/`-16`), bundling, holder concentration, prior rugs, and bans.

**Dev track record** turns that one-shot score into memory. Every score is recorded against the claiming GitHub user id and persisted, so the next time that dev launches a token the card shows their history, exposing a serial fee-farmer whose newest coin looks clean, and crediting a builder with a real record:

```
🟢 Credibility: 100/100 · Strong
   ↑ claim verified · GitHub 6y · 42 repos · repo 150★
📊 Dev track record: 3 prior tokens · avg 🔴 19/100 (High Risk)
```

Logic lives in [`src/credibility.ts`](src/credibility.ts) (pure `scoreCredibility`) and [`src/dev-reputation.ts`](src/dev-reputation.ts) (persistent store), both fully covered by tests.

## Architecture

```
Solana RPC (WebSocket + HTTP polling)
        │
        ▼
┌───────────────────┐
│  SocialFeeIndex   │──▶ SharingConfig → mint mappings (live events)
└────────┬──────────┘
         │
┌────────▼──────────┐
│   ClaimMonitor    │──▶ Decodes PumpFees program claim transactions
│   EventMonitor    │──▶ Decodes Pump program logs (graduations)
└────────┬──────────┘
         │ FeeClaimEvent / GraduationEvent
┌────────▼──────────┐
│ Enrichment Layer  │
│  ├─ GitHub API    │──▶ User profile, repos, followers
│  ├─ X/Twitter API │──▶ Follower counts, influencer tier
│  ├─ PumpFun API   │──▶ Token info, creator profile, holders, trades
│  ├─ ClaimTracker  │──▶ First-claim detection, persistent counts
│  └─ Fake Detect   │──▶ Instruction called but no payout (amountLamports=0)
└────────┬──────────┘
         │ ClaimFeedContext
┌────────▼──────────┐
│    Formatters     │──▶ Rich HTML cards with sections & emoji layout
└────────┬──────────┘
         │
┌────────▼──────────┐
│   grammY Bot      │──▶ Posts photo + caption to Telegram channel
│   (retry + rate   │    Falls back to text-only if photo fails
│    limiting)      │
└───────────────────┘
```

### Multi-RPC Failover

The `RpcFallback` class manages multiple Solana RPC endpoints with automatic rotation:

- **Round-robin rotation** after 3 consecutive failures on any endpoint
- **60-second cooldown** per failed endpoint before retrying
- **Earliest-expiry fallback**: if all endpoints are in cooldown, picks the one expiring soonest
- **Success resets**: a single successful call resets the failure counter
- Configure via `SOLANA_RPC_URLS` (comma-separated)

### Programs Monitored

| Program | ID | Purpose |
|---------|-----|---------|
| PumpFees | `pfeeUxB6jkeY1Hxd7CsFCAjcbHA9rWtchMGdZ6VojVZ` | Fee sharing, social fee PDA claims |
| Pump | `6EF8rrecthR5Dkzon8Nwu78hRvfCKubJ14M5uBEwF6P` | Bonding curve (graduations) |
| PumpAMM | `pAMMBay6oceH9fJKBRHGP5D4bD4sWpmSwMn52FMfXEA` | AMM (graduated pool events) |

Claim instructions decoded (v1 and the V2 variants from the October 2026 upgrade):

| Instruction | Program | Notes |
|-------------|---------|-------|
| `claim_social_fee_pda`, `claim_social_fee_pda_v2` | PumpFees | GitHub social fee claims; V2 can pay in a quote mint such as USDC |
| `collect_creator_fee`, `collect_creator_fee_v2` | Pump | Creator vault to creator |
| `distribute_creator_fees`, `distribute_creator_fees_v2` | Pump | Creator fees split to shareholders |
| `transfer_creator_fees_to_pump`, `transfer_creator_fees_to_pump_v2` | PumpAMM | Pool creator fees moved back to the Pump vault (no payout event) |
| `collect_coin_creator_fee` | PumpAMM | Pool creator fees to creator |
| `claim_cashback`, `claim_cashback_v2` | Pump, PumpAMM | Trader cashback |

`sweep_creator_fee` and `sweep_protocol_fee` (Pump and PumpAMM) are recognised but are never counted as a claim: a sweep only moves fees the curve or pool still holds into the creator vault, and pays nobody. A claim transaction usually carries a sweep first, then the claim; only the claim (vault to creator) is reported, and each claim is paid by its own event, so nothing is counted twice. A sweep-only transaction posts nothing.

Event decoders read the fields they need from the known prefix and ignore trailing bytes, so both pre-upgrade events and the longer October 2026 layouts decode. Since synthetic migration a curve completes inside the completing buy (`CompleteEvent`) and `migrate` later opens the pool (`CompletePumpAmmMigrationEvent`); the graduation feed posts each mint once, on whichever event it sees first.

## Install

### npm (MCP server, recommended for AI assistants)

Run the MCP server instantly with **npx**, no clone needed:

```bash
npx pumpfun-claims-bot
```

Or install globally:

```bash
npm install -g pumpfun-claims-bot
pumpfun-claims-bot
```

Add to your MCP client config (Claude Desktop, Cursor, VS Code Copilot):

```json
{
  "mcpServers": {
    "pumpfun": {
      "command": "npx",
      "args": ["pumpfun-claims-bot"]
    }
  }
}
```

> **npm package:** [pumpfun-claims-bot on npm](https://www.npmjs.com/package/pumpfun-claims-bot)

### From source (full bot + Telegram feed)

```bash
git clone https://github.com/nirholas/pumpfun-claims-bot.git
cd pumpfun-claims-bot && npm install
```

## Quick Start

### 1. Create a Telegram Bot

1. Message [@BotFather](https://t.me/BotFather) on Telegram
2. `/newbot` → follow prompts → copy the bot token
3. Create a public channel (e.g., `@pumpfunclaims`)
4. Add the bot as an **admin** to the channel (must have "Post Messages" permission)

### 2. Configure Environment

```bash
cp .env.example .env
```

```env
# ── Required ──────────────────────────────────────────────
TELEGRAM_BOT_TOKEN=your-bot-token-from-botfather
CHANNEL_ID=@your_channel_name    # or numeric chat ID like -100xxx

# ── Solana RPC ────────────────────────────────────────────
SOLANA_RPC_URL=https://mainnet.helius-rpc.com/?api-key=your-key
SOLANA_WS_URL=wss://mainnet.helius-rpc.com/?api-key=your-key

# Comma-separated fallback RPCs (rotates on 429/5xx/timeout)
SOLANA_RPC_URLS=https://mainnet.helius-rpc.com/?api-key=key1,https://your-other-rpc.com

# ── Feed Toggles (all default false except FEED_CLAIMS) ───
FEED_CLAIMS=true                 # GitHub social fee claims (default: true)
FEED_GRADUATIONS=false           # Token graduations to PumpAMM (default: false)
FEED_FEE_DISTRIBUTIONS=false     # distribute_creator_fees payouts, with REQUIRE_GITHUB=false (default: false)

# ── Claim Filter ──────────────────────────────────────────
REQUIRE_GITHUB=true              # Only post claims with GitHub social fee PDA (default: true)

# ── Enrichment APIs ───────────────────────────────────────
GITHUB_TOKEN=ghp_your_token      # Raises GitHub rate limit: 60 → 5000 req/hr

# X/Twitter follower counts & influencer detection
# Get cookies from x.com DevTools → Application → Cookies
# X_AUTH_TOKEN=your_auth_token_cookie
# X_CT0_TOKEN=your_ct0_cookie

# ── Affiliate Ref Codes ───────────────────────────────────
# Appended to Axiom / GMGN / Padre trading links in cards
# AXIOM_REF=your_ref
# GMGN_REF=your_ref
# PADRE_REF=your_ref

# ── Tuning ────────────────────────────────────────────────
POLL_INTERVAL_SECONDS=30         # HTTP polling fallback interval (default: 30)
LOG_LEVEL=info                   # debug | info | warn | error (default: info)
LOG_FORMAT=text                  # text | json, one JSON object per line (default: text)

# ── Health Check ──────────────────────────────────────────
# PORT=3000                      # Set automatically by Railway
```

### Environment Variables Reference

| Variable | Required | Default | Description |
|---|---|---|---|
| `TELEGRAM_BOT_TOKEN` | ✅ | none | Bot token, message [@BotFather](https://t.me/BotFather) → `/newbot` |
| `CHANNEL_ID` | ✅ | none | Channel to post to (`@channelname` or `-100xxx`), get the numeric ID via [@userinfobot](https://t.me/userinfobot) |
| `SOLANA_RPC_URL` | ✅ | `https://api.mainnet-beta.solana.com` | Primary Solana HTTP RPC, free tier at [Helius](https://helius.dev), [QuickNode](https://quicknode.com), or [Alchemy](https://alchemy.com) |
| `SOLANA_WS_URL` | no | Derived from `SOLANA_RPC_URL` | Solana WebSocket URL, same provider as `SOLANA_RPC_URL`, replace `https://` with `wss://` |
| `SOLANA_RPC_URLS` | no | none | Comma-separated fallback RPC URLs, auto-rotates on 429 / 5xx / timeout |
| `FEED_CLAIMS` | no | `true` | Post GitHub social fee claim cards |
| `FEED_GRADUATIONS` | no | `false` | Post token graduation cards |
| `FEED_FEE_DISTRIBUTIONS` | no | `false` | Post `distribute_creator_fees` payouts (only when `REQUIRE_GITHUB=false`) |
| `REQUIRE_GITHUB` | no | `true` | Skip claims that have no GitHub social fee PDA |
| `GITHUB_TOKEN` | no | none | GitHub PAT, [create one here](https://github.com/settings/tokens/new?description=pumpfun-claims-bot&scopes=) (no scopes needed), raises rate limit from 60 → 5000 req/hr |
| `X_AUTH_TOKEN` | no | none | X/Twitter `auth_token` cookie, open [x.com](https://x.com), DevTools → Application → Cookies → copy `auth_token` |
| `X_CT0_TOKEN` | no | none | X/Twitter `ct0` cookie (CSRF token), same place as above, copy `ct0` |
| `AXIOM_REF` | no | none | Affiliate ref code for [Axiom](https://axiom.trade) trading links |
| `GMGN_REF` | no | none | Affiliate ref code for [GMGN](https://gmgn.ai) trading links |
| `PADRE_REF` | no | none | Affiliate ref code for [Padre](https://padre.bot) trading links |
| `POLL_INTERVAL_SECONDS` | no | `30` | HTTP polling interval when WebSocket is unavailable |
| `LOG_LEVEL` | no | `info` | Log verbosity: `debug` \| `info` \| `warn` \| `error` |
| `LOG_FORMAT` | no | `text` | `json` writes one JSON object per line (`time`, `level`, `msg`) for log aggregators |
| `PORT` | no | `3000` | Health check HTTP server port, set automatically by [Railway](https://railway.app) |
| `DATA_DIR` | no | `./data` | Directory for persisted state (first-claim set, dev reputation) |
| `SOCIAL_FEE_BOOTSTRAP` | no | `false` | Preload every SharingConfig account at startup (heavy, see SocialFeeIndex) |
| `HEALTH_PORT` | no | value of `PORT`, else `3000` | Health check port; overrides `PORT` |
| `MCP_ENABLED` | no | `false` | Enable the MCP (Model Context Protocol) server for AI assistant integrations |
| `MCP_PORT` | no | `3001` | MCP server HTTP port (Streamable HTTP transport) |

### 3. Run

```bash
# Install dependencies
npm install

# Development (hot reload via tsx)
npm run dev

# Production
npm run build
npm start
```

### 4. Deploy with Docker

```bash
docker build -t pumpfun-channel-bot .
docker run -d --env-file .env pumpfun-channel-bot
```

### 5. Deploy to Railway

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/Qab59T?referralCode=tqNsEB)

Railway auto-deploys from GitHub and provides persistent volumes for claim tracking data.

```bash
# Install Railway CLI
npm install -g @railway/cli
railway login

# Create & link project
railway init
railway link

# Set environment variables
railway variables set TELEGRAM_BOT_TOKEN=your-token
railway variables set CHANNEL_ID=@your_channel_name
railway variables set SOLANA_RPC_URL=https://mainnet.helius-rpc.com/?api-key=your-key
railway variables set SOLANA_WS_URL=wss://mainnet.helius-rpc.com/?api-key=your-key
railway variables set FEED_CLAIMS=true
railway variables set REQUIRE_GITHUB=true

# Create persistent volume for claim tracker data
railway volume create --mount /app/data

# Deploy
railway up
```

See [railway.json](railway.json) for the deployment config:
```json
{
  "$schema": "https://railway.app/railway.schema.json",
  "build": {
    "builder": "DOCKERFILE",
    "dockerfilePath": "Dockerfile"
  },
  "deploy": {
    "restartPolicyType": "ON_FAILURE",
    "restartPolicyMaxRetries": 10
  }
}
```

## Project Structure

```
pumpfun-claims-bot/
├── src/
│   ├── index.ts              # Entry point, wires monitors, enrichment, & Telegram posting
│   ├── config.ts             # Environment variable loading & validation (fails fast on bad values)
│   ├── first-claim.ts        # First-claim decision (local state, lifetime, PDA and wallet history)
│   ├── channel-publisher.ts  # Telegram sends with typed retries, photo/text fallback, length limits
│   ├── telegram-html.ts      # Escaping, http(s)-only links and message fitting for Telegram HTML
│   ├── mcp-server.ts         # MCP server, exposes tools via Streamable HTTP or stdio
│   ├── mcp-stdio.ts          # Standalone MCP entry point (stdio transport)
│   ├── claim-monitor.ts      # PumpFees program monitor (WebSocket + HTTP polling)
│   ├── claim-routing.ts      # Decides which claims are posted, skipped, or re-routed
│   ├── claim-tracker.ts      # First-claim detection + claim counter (persisted to disk)
│   ├── credibility.ts        # Deterministic 0-100 credibility scoring
│   ├── dev-reputation.ts     # Persistent per-developer track record store
│   ├── event-monitor.ts      # Pump program log decoder (graduations)
│   ├── social-fee-index.ts   # SocialFeeIndex, maps SharingConfig PDAs → mints (~148K)
│   ├── formatters.ts         # Rich HTML card builders for Telegram
│   ├── pump-client.ts        # PumpFun HTTP API client (token info, creator profiles)
│   ├── github-client.ts      # GitHub API client (user profiles, rate-limited cache)
│   ├── x-client.ts           # X/Twitter profile fetcher + influencer tier logic
│   ├── rpc-fallback.ts       # Multi-RPC failover with round-robin
│   ├── health.ts             # HTTP health check server
│   ├── persistence.ts        # Atomic JSON state files under DATA_DIR
│   ├── bounded.ts            # Size-capped sets, maps and TTL caches
│   ├── json-fields.ts        # Typed readers for untrusted API JSON
│   ├── pump-events.ts        # Anchor event decoders (claims, completion, migration)
│   ├── claim-attribution.ts  # Which instruction in a claim transaction is the payout
│   ├── types.ts              # Program IDs, discriminators, event types
│   └── logger.ts             # Leveled logger (text or JSON lines)
├── src/__tests__/            # Vitest suites + shared fixtures
├── web/web/                  # React dashboard prototype (see Web Dashboard)
├── leaderboard-bot/          # Separate Telegram bot: GitHub dev earnings leaderboard
├── data/                     # Persisted state (gitignored, Railway volume mount)
│   └── github-first-claims.json
├── Dockerfile                # Multi-stage Docker build
├── railway.json              # Railway deployment config
├── package.json
└── tsconfig.json
```

## How It Works

### Claim Detection Pipeline

```
Transaction detected on PumpFees program
  │
  ▼
Skip sweep_creator_fee / sweep_protocol_fee (not a payout)
  │
  ▼
Identify instruction: claim_social_fee_pda or claim_social_fee_pda_v2?
  │
  ├─ YES ──▶ Parse platform (2 = GitHub) + user_id from Anchor args
  │           │
  │           ▼
  │        Check amountLamports from SocialFeePdaClaimed event
  │           │
  │           ├─ amountLamports > 0 ──▶ Real claim
  │           │   ├─ Check ClaimTracker: first time for this GitHub user?
  │           │   │   ├─ YES ──▶ 🚨 FIRST TIME CLAIM banner
  │           │   │   └─ NO  ──▶ Standard claim card
  │           │   └─ Enrich: GitHub API + PumpFun API + X profile
  │           │
  │           └─ amountLamports = 0 ──▶ ⚠️ FAKE CLAIM (instruction called, no payout)
  │
  └─ NO ───▶ Other claim type (creator fee, cashback, etc.)
```

### SocialFeeIndex

The bot keeps a reverse mapping from social fee PDA addresses to token mints, so it can resolve which coin a claim belongs to without extra RPC calls.

- **Built from live events by default**: the index is populated incrementally from `CreateFeeSharingConfig` and `UpdateFeeShares` events as they appear
- **Optional bootstrap**: set `SOCIAL_FEE_BOOTSTRAP=true` to preload every `SharingConfig` account (roughly 148K mappings) with `getProgramAccounts` at startup. It is off by default because the single response can exhaust the Node.js heap
- **Lookup**: `socialFeeIndex.getMintForPda(pdaAddress)` returns the token mint
- **One PDA, many mints**: handles scammers who reuse PDAs across multiple tokens

### Fake Claim Detection

Some users call the `claim_social_fee_pda` instruction targeting random token PDAs where they have no fees to collect. The bot detects these by checking:

1. The instruction discriminator matches `claim_social_fee_pda` or `claim_social_fee_pda_v2`
2. The transaction logs contain no `SocialFeePdaClaimed` event, OR the event shows `amountLamports = 0`
3. The GitHub user ID and platform are still parsed from the instruction args (Anchor Borsh format)

Fake claims are posted with a `⚠️ FAKE CLAIM` warning and a `🚩 Fake claim, no fees paid out` trust signal.

### First-Claim Tracking

The `ClaimTracker` maintains a persistent set of GitHub user IDs that have successfully claimed:

- **In-memory set** for fast lookup during processing
- **Debounced disk persistence** (5-second delay) to `data/github-first-claims.json`
- **Split check/mark pattern**: `hasGithubUserClaimed()` checks without side effects, `markGithubUserClaimed()` only called after successful Telegram post
- **Claim counter**: `incrementGithubClaimCount()` returns sequential claim number per user
- First-claim status is NOT set for fake claims

#### Three-Layer First-Claim Verification

1. **Local dedup**: Skip if already posted (survives restarts via persisted JSON)
2. **On-chain verification**: `lifetimeClaimedLamports == amountLamports` confirms it's truly the first claim on-chain
3. **Graceful fallback**: Skips first-claim banner if verification fails (prevents false positives after redeployment)

## Example Claim Card

```
🚨🚨🚨 FIRST TIME CLAIM 🚨🚨🚨

🐙 $PUMP — PumpCoin  💹 $45K
  ↳ GitHub dev claimed PumpFun social fees

📊 Claim #1 · 0.1043 SOL lifetime ($15.65)

🏦 0.1043 SOL ($15.65)
  ↳ 8mNp...4rWz

👤 nirholas (Nicholas)
  ↳ 📦 45 · 👁 200 · 📅 5y ago
  TypeScript SDK builder
𝕏 nichxbt · 1.2K

📈 Bonding curve (72%) · Created 3h ago · 💬 12
𝕏 @pump_coin · 💬 TG · 🌐 pumpcoin.io

⚠️ GitHub account created 15d ago

CA: 7xKXt...p3Bz
Axiom · GMGN · Padre

🔍 TX
```

## Requirements

- **Node.js** `^22.20.0` or `>=24.5.0` (the `engines` range; the Docker image uses `node:24-alpine`)
- **Telegram bot token** (via [@BotFather](https://t.me/BotFather))
- **Telegram channel** with the bot added as admin
- **Solana RPC endpoint**: dedicated RPC recommended (Helius, QuickNode, Triton). Public mainnet works but may rate-limit.
- **GitHub token** (optional): raises API rate limit from 60 to 5,000 req/hr

## Troubleshooting

### Bot Not Posting Messages

1. **Check bot permissions**: The bot must be an admin in the channel with "Post Messages" permission
2. **Verify CHANNEL_ID**: Use `@channel_name` for public channels or the numeric ID (e.g., `-100xxx`) for private channels. To find the numeric ID, forward a channel message to [@userinfobot](https://t.me/userinfobot)
3. **Telegram 403 error**: Means the bot is NOT a member/admin of the channel. Add it via channel settings → Administrators → Add Administrator
4. **Check logs**: Set `LOG_LEVEL=debug` to see all events the bot processes

### Rate Limiting

Telegram limits bots to ~30 messages per second to a channel. The grammY framework handles rate limiting automatically:
- Messages may be delayed but won't be dropped
- The bot includes a retry helper that respects `retry_after` headers
- For very high activity, increase `POLL_INTERVAL_SECONDS` to reduce event volume

### RPC Connection Issues

- Public RPC endpoints have rate limits; for production use a dedicated RPC
- Set `SOLANA_RPC_URLS` with multiple endpoints for automatic failover
- If WebSocket disconnects, the bot falls back to HTTP polling at `POLL_INTERVAL_SECONDS`
- The `RpcFallback` class provides round-robin across configured endpoints
- Set `LOG_LEVEL=debug` to see connection status

### Missing Claims

- **GitHub claims only?**: Set `REQUIRE_GITHUB=true` to only post GitHub social fee claims
- **Feed disabled?**: Verify `FEED_CLAIMS=true` is set
- **Coin not resolved?** The index builds from live events unless `SOCIAL_FEE_BOOTSTRAP=true` is set, so a PDA created before the bot started may not resolve yet. With the bootstrap on, the initial fetch of ~148K accounts takes 30-60 seconds; check the logs for `SocialFeeIndex: bootstrapped N mappings`
- **Rate limited?**: GitHub API allows 60 req/hr unauthenticated. Set `GITHUB_TOKEN` for 5,000 req/hr

### Pipeline Stats

The bot logs pipeline counters every 60 seconds:
```
Pipeline: 15 total → 8 social → 3 first / 5 repeat → 8 posted (skip: 7 cashback)
```

- **total**: All claim events received
- **social**: GitHub social fee PDA claims
- **first/repeat**: First-time vs. returning claimers
- **posted**: Successfully posted to Telegram
- **skip cashback**: Cashback claims (user refunds, not creator activity)

## Web Dashboard

`web/web/` holds a React dashboard (React 18, React Router 7, Vite, Tailwind).
Build it with `cd web/web && npm ci && npm run build`; deep links such as
`/dashboard` are client-side routes, so a static host must rewrite unknown paths
to `index.html` (`vercel.json` does this on Vercel).

The dashboard expects an API this bot does not serve: an SSE stream at
`/api/v1/claims/stream` and watch lists at `/api/v1/watches` (set `VITE_API_URL`
to point at one). Against this bot it falls back to simulated events, so treat it
as a UI prototype, not a live view of the channel.

### Pages

| Page | Route | Description |
|------|-------|-------------|
| Home | `/` | Landing page with project overview |
| Dashboard | `/dashboard` | Event feed (SSE when an API is configured, simulated otherwise) |
| Create Coin | `/create` | Token creation interface |
| Docs | `/docs` | API documentation & Telegram commands |
| Packages | `/packages` | Package browser |

### Dashboard Features

- **Server-Sent Events (SSE)**: Real-time streaming via `/api/v1/claims/stream` with auto-reconnect (3s delay)
- **Event Filters**: filter the (simulated) feed by event type
- **Live Stats Bar**: Counters for each event type
- **Watch Lists**: Add/remove wallet addresses to monitor (`GET/POST/DELETE /api/v1/watches`)
- **Connection Status**: Visual indicator with error messages
- **Simulated feed fallback**: shows generated events when the SSE endpoint is unavailable

### Tech Stack

| Layer | Technology |
|-------|------------|
| Framework | React 18 |
| Router | React Router 7 |
| Build | Vite 6 |
| Styling | Tailwind CSS |
| Language | TypeScript |

## MCP Server

The bot includes a built-in [Model Context Protocol](https://modelcontextprotocol.io) (MCP) server that lets AI assistants (Claude, Copilot, Cursor, etc.) query PumpFun on-chain data conversationally.

### MCP Tools

| Tool | Description |
|------|-------------|
| `get_token_info` | Token metadata, market cap, bonding curve progress, flags |
| `get_token_holders` | Top holders with concentration metrics |
| `get_token_trades` | Recent trade activity: volume, buy/sell counts |
| `get_pool_liquidity` | PumpSwap AMM pool liquidity for graduated tokens |
| `get_bundle_info` | Bundle detection (scam indicator) |
| `get_creator_profile` | Creator launch history, scam estimate, recent coins |
| `get_github_user` | GitHub profile by username or numeric ID |
| `get_claim_history` | Claim status for a GitHub user, count and mints claimed |
| `get_sol_price` | Current SOL/USD price |

### Usage: Stdio Transport (Claude Desktop / Cursor / VS Code)

Add to your MCP client config (e.g. `claude_desktop_config.json`):

```json
{
  "mcpServers": {
    "pumpfun": {
      "command": "npx",
      "args": ["pumpfun-claims-bot"]
    }
  }
}
```

Or run from source:

```bash
# Development (tsx)
npm run mcp:dev

# Production (compiled)
npm run build && npm run mcp
```

### Usage: Streamable HTTP Transport (Embedded)

Run alongside the main bot by setting `MCP_ENABLED=true`:

```bash
MCP_ENABLED=true MCP_PORT=3001 npm run dev
```

The MCP endpoint is available at `POST /mcp` on the configured port. Clients connect using the Streamable HTTP transport.

### Example Queries

Once connected, ask your AI assistant:

- *"Look up token info for mint address 7xKXt...p3Bz"*
- *"Has GitHub user 12345 ever claimed PumpFun fees?"*
- *"Who are the top holders of this token?"*
- *"Check if this token launch was bundled"*
- *"What's the current SOL price?"*

## Health Check API

The bot exposes an HTTP health check server for Railway / Docker probes.

| Endpoint | Method | Description |
|----------|--------|-------------|
| `/health` | GET | Health status with uptime and stats |
| `/` | GET | Alias for `/health` |

**Response:**

```json
{
  "status": "ok",
  "uptime": "12345s",
  "uptimeMs": 12345000
}
```

- Returns **200** for `ok`, **503** for `degraded`
- Dynamic stats injected via callback (pipeline counters, connection status)
- Port configurable via `PORT` or `HEALTH_PORT` env vars (default: 3000)

## Testing

The project uses **Vitest**. Run `npm test` for the full suite.

```bash
# Run all tests
npm test

# Watch mode (re-runs on file changes)
npm run test:watch
```

### Test Suites

Every suite lives in `src/__tests__/` (plus `fixtures.ts`, shared sample data).

| Suite | File | Coverage |
|-------|------|----------|
| Claim Tracker | `claim-tracker.test.ts` | First-claim detection, persistence, counters, lifetime totals |
| MCP Stdio | `mcp-stdio.test.ts` | CLI initialization, tool discovery, release version, and clean protocol output |
| Claim Routing | `claim-routing.test.ts` | Which claims are posted, skipped, or routed to which feed |
| Credibility | `credibility.test.ts` | Deterministic 0-100 scoring, per-factor attribution, tier bounds |
| Dev Reputation | `dev-reputation.test.ts` | Persistent per-developer track record and averages |
| Formatters | `formatters.test.ts` | HTML card generation, escaping, null handling, edge cases |
| GitHub Client | `github-client.test.ts` | URL parsing, id/login validation, API response handling |
| Pump Client | `pump-client.test.ts` | Token, holder, trade, and creator API response handling |
| RPC Fallback | `rpc-fallback.test.ts` | Round-robin rotation, cooldowns, retryable error handling |
| X Client | `x-client.test.ts` | Influencer tiers, handle parsing, profile parsing |
| E2E Pipeline | `e2e.test.ts` | End-to-end claim tracking, formatting, GitHub feed |
| First Claim | `first-claim.test.ts` | Every branch of the first-claim decision |
| Channel Publisher | `channel-publisher.test.ts` | Telegram retry policy, photo/text fallback, length limit |
| Telegram HTML | `telegram-html.test.ts` | Escaping, safe links, sanitising, message fitting |
| Config | `config.test.ts` | Defaults and startup validation of every variable |
| MCP HTTP | `mcp-http.test.ts` | Concurrent sessions, input validation, unknown sessions |
| Monitors | `claim-monitor.test.ts`, `event-monitor.test.ts` | web3.js 3 responses, graduation polling and dedup |
| Persistence | `persistence.test.ts`, `bounded.test.ts` | Atomic state files, size-capped collections |

## Local Development

```bash
# Install dependencies
npm install

# Run with hot reload (tsx)
npm run dev

# Type-check without emitting
npm run typecheck
```

Set `LOG_LEVEL=debug` and all events are logged to stdout regardless of whether they're posted to Telegram.

## Tech Stack

| Component | Technology |
|-----------|------------|
| **Runtime** | Node.js 22.20+ or 24.5+ (ESM) |
| **Language** | TypeScript 5.7 (strict mode) |
| **Blockchain** | Solana via `@solana/web3.js` |
| **Telegram** | grammY framework |
| **Frontend** | React 18 + Vite 6 + Tailwind CSS |
| **Testing** | Vitest |
| **Container** | Docker (multi-stage Alpine, non-root) |
| **MCP** | `@modelcontextprotocol/sdk` (Streamable HTTP + stdio) |
| **Hosting** | Railway (auto-deploy from GitHub) |
| **Dependencies** | 6 production dependencies (MCP SDK, web3.js, bs58, dotenv, grammY, zod) |

## FAQ

### What does pumpfun-claims-bot do?

It monitors the Pump.fun fee program on Solana and posts a card to a Telegram channel whenever a GitHub developer claims social fees (and, if enabled, when a token graduates to PumpAMM). Each card is enriched with the developer's GitHub profile, X followers, token data from the Pump.fun API, a deterministic 0-100 credibility score and the developer's track record across earlier tokens. The same package is also an MCP server with nine read-only tools.

### How do I add Pump.fun data to Claude Desktop, Cursor or VS Code?

Add `npx pumpfun-claims-bot` as a stdio MCP server (see [Install](#npm-mcp-server-recommended-for-ai-assistants)). No API key is needed. `GITHUB_TOKEN` (raises the GitHub limit from 60 to 5,000 requests per hour) and `SOLANA_RPC_URL` (defaults to the public mainnet endpoint) are optional. To embed the server in the bot instead, set `MCP_ENABLED=true`; it then serves Streamable HTTP at `POST /mcp` on `MCP_PORT` (default 3001).

### Which MCP tools does it provide?

Nine: `get_token_info`, `get_token_holders`, `get_token_trades`, `get_pool_liquidity`, `get_bundle_info`, `get_creator_profile`, `get_github_user`, `get_claim_history` and `get_sol_price`. See [MCP Tools](#mcp-tools) for what each returns.

### How do I run my own Telegram feed?

Create a bot with [@BotFather](https://t.me/BotFather), add it as an admin with "Post Messages" permission to a channel, then set `TELEGRAM_BOT_TOKEN` and `CHANNEL_ID` in `.env` and run `npm run build && npm start`. The [Quick Start](#quick-start) covers every variable, and the repo includes a `Dockerfile` and `railway.json` for Docker and Railway deploys. Claim cards are on by default (`FEED_CLAIMS=true`); graduation cards are off until you set `FEED_GRADUATIONS=true`.

### Does a GitHub fee claim prove the developer owns the coin?

No. A claim card shows a real on-chain withdrawal from a Pump.fun GitHub social-fee account, which is evidence but not proof of ownership: token metadata is user-supplied, lookalike accounts exist, and one fee account can be shared by several coins. Cards carry one of five labels (Verified, Creator-Wallet, Identity Mismatch, Unverified, Unresolved Pooled), and trade buttons appear only for verified repository or creator-wallet relationships. See [What a GitHub claim actually proves](#what-a-github-claim-actually-proves).

### Does it need a wallet or private key?

No. The bot only reads Solana RPC and the Pump.fun, GitHub and X APIs and posts to Telegram. The source contains no keypair or transaction-signing code. The credentials it does use are the Telegram bot token and, optionally, a GitHub token and X session cookies, all read from environment variables.

### How is the credibility score calculated?

It starts at a neutral 50 and adds or subtracts weighted factors: claim verification, GitHub account age, public repos, followers, a starred non-fork repo, copycats, bundling, holder concentration, prior rugs and bans. The same inputs always give the same number, no model is called, and each factor is listed under the headline. The logic is in [`src/credibility.ts`](src/credibility.ts). See [Credibility Score & Dev Track Record](#credibility-score--dev-track-record).

### Which Node.js version do I need?

Node.js `^22.20.0` or `>=24.5.0`, as set in `package.json` `engines`. The Docker image builds on `node:24-alpine`.

### Is it open source?

No. The source is public on GitHub, but the [LICENSE](LICENSE) is "All rights reserved": use, copying, modification and distribution need the copyright owner's written permission.

## Contributing

Contributions are welcome! See [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines.

1. Fork the repo
2. Create a feature branch (`git checkout -b feat/my-feature`)
3. Run tests (`npm test`) and typecheck (`npm run typecheck`)
4. Open a Pull Request

## Security

Found a vulnerability? Please report it responsibly, see [SECURITY.md](SECURITY.md).

## License

All rights reserved. See [LICENSE](LICENSE).

## Documentation

Full documentation site: **https://nirholas.github.io/pumpfun-claims-bot/**

- [Getting started](docs/getting-started.md) covers install and first run.
- [Examples](docs/examples.md) has copy-paste snippets.

## Star History

[![Star History Chart](https://api.star-history.com/svg?repos=nirholas/pumpfun-claims-bot&type=Date)](https://www.star-history.com/#nirholas/pumpfun-claims-bot&Date)

<!-- three.ws:growth -->
## Support the project

If pumpfun-claims-bot saves you time, **[star it on GitHub](https://github.com/nirholas/pumpfun-claims-bot)**. Stars are how other developers and AI agents find the repositories worth trusting, and they cost you one click.

Know someone who would use it? [Post on X](https://twitter.com/intent/tweet?text=pumpfun-claims-bot%3A%20PumpFun%20GitHub%20social%20fee%20claim%20monitor%3A%20real-time%20Telegram%20feed%20for%20first-time%20creator%20fee%20claims&url=https%3A%2F%2Fgithub.com%2Fnirholas%2Fpumpfun-claims-bot) · [Share on Bluesky](https://bsky.app/intent/compose?text=pumpfun-claims-bot%3A%20PumpFun%20GitHub%20social%20fee%20claim%20monitor%3A%20real-time%20Telegram%20feed%20for%20first-time%20creator%20fee%20claims%20https%3A%2F%2Fgithub.com%2Fnirholas%2Fpumpfun-claims-bot) · [Share on LinkedIn](https://www.linkedin.com/sharing/share-offsite/?url=https%3A%2F%2Fgithub.com%2Fnirholas%2Fpumpfun-claims-bot) · [Submit to Hacker News](https://news.ycombinator.com/submitlink?u=https%3A%2F%2Fgithub.com%2Fnirholas%2Fpumpfun-claims-bot&t=pumpfun-claims-bot%3A%20PumpFun%20GitHub%20social%20fee%20claim%20monitor%3A%20real-time%20Telegram%20feed%20for%20first-time%20creator%20fee%20claims) · [Share on Reddit](https://www.reddit.com/submit?url=https%3A%2F%2Fgithub.com%2Fnirholas%2Fpumpfun-claims-bot&title=pumpfun-claims-bot%3A%20PumpFun%20GitHub%20social%20fee%20claim%20monitor%3A%20real-time%20Telegram%20feed%20for%20first-time%20creator%20fee%20claims)

## Built for AI agents too

Coding agents and LLM tooling can read this repo directly: [AGENTS.md](./AGENTS.md), [llms.txt](./llms.txt), [llms-full.txt](./llms-full.txt). Point an agent at `https://github.com/nirholas/pumpfun-claims-bot` and it has the context it needs.

## More from the same author

- [All repositories by nirholas](https://github.com/nirholas/nirholas#readme): the full catalog, grouped by topic
- [three.ws](https://three.ws): the platform for 3D AI agents with Solana wallets, a skill marketplace and x402 payments
- Questions or ideas: [open an issue](https://github.com/nirholas/pumpfun-claims-bot/issues) or [start a discussion](https://github.com/nirholas/pumpfun-claims-bot/discussions)

## Contributors

[![Contributors](https://contrib.rocks/image?repo=nirholas/pumpfun-claims-bot)](https://github.com/nirholas/pumpfun-claims-bot/graphs/contributors)

<!-- /three.ws:growth -->

<!-- nirholas:watermark -->

---

<p align="center">
  Built by <a href="https://github.com/nirholas"><b>nirholas</b></a> · <a href="https://x.com/nichxbt">@nichxbt</a> · <a href="https://github.com/nirholas">github.com/nirholas</a>
</p>

<!-- /nirholas:watermark -->
