# AGENTS.md

Operating notes for AI coding agents (Claude Code, Codex, Cursor, Copilot and others) working in this repository. Everything here is derived from the files in the tree, so trust it over guesses and update it when the facts change.

## What this repository is

pumpfun-claims-bot is a TypeScript Telegram channel bot and MCP server for Pump.fun on Solana. The bot watches the PumpFees program (GitHub social fee claims) and, optionally, the Pump program (graduations), enriches each event, and posts a card to a Telegram channel. The npm package `pumpfun-claims-bot` ships the MCP server: `bin` is `dist/mcp-stdio.js`, which serves nine read-only tools over stdio. The bot never signs or sends a Solana transaction.

- Docs site (GitHub Pages, served from `docs/` on `main`): https://nirholas.github.io/pumpfun-claims-bot/
- Source: https://github.com/nirholas/pumpfun-claims-bot
- License: all rights reserved (see `LICENSE`). Do not add licensing language elsewhere.

## Layout

- `src/index.ts`: bot entry point. Wires the monitors, enrichment and Telegram posting.
- `src/mcp-server.ts`, `src/mcp-stdio.ts`: the MCP server (stdio and Streamable HTTP at `POST /mcp`) and its tool definitions.
- `src/claim-monitor.ts`, `src/event-monitor.ts`, `src/pump-events.ts`, `src/claim-attribution.ts`: on-chain decoding.
- `src/credibility.ts`, `src/dev-reputation.ts`, `src/first-claim.ts`, `src/claim-tracker.ts`: scoring and first-claim logic.
- `src/config.ts`: every environment variable, validated at startup. A new variable goes here, in `.env.example`, and in the README table.
- `src/__tests__/`: Vitest suites and shared fixtures.
- `web/web/`: React dashboard prototype (separate `package.json`, not part of the npm package).
- `leaderboard-bot/`: separate Telegram bot with its own `package.json`.
- `docs/`: the Pages site (`index.html`) and Markdown guides.
- `plugins/pumpfun-claims-intel/`, `.claude-plugin/`: Claude Code plugin that starts the MCP server with `npx`.
- `server.json`, `glama.json`: MCP Registry and Glama listings.

## Commands

| Task | Command |
|---|---|
| install | `npm install` |
| dev (bot, hot reload) | `npm run dev` |
| build | `npm run build` |
| run built bot | `npm start` |
| run MCP server from source | `npm run mcp:dev` |
| test | `npm test` |
| typecheck | `npm run typecheck` |
| lint | `npm run lint` |
| all checks | `npm run check` |
| container | `docker build .` |

Node.js must satisfy `engines` in `package.json` (`^22.20.0 || >=24.5.0`). Run `npm run check` before calling a change finished. If a command fails on code you did not touch, say so in your report.

## Rules

- TypeScript is strict. Do not loosen `tsconfig.json` to silence an error.
- Never commit `.env` or any token. Configuration comes from environment variables only.
- The bot is read-only on-chain. Do not add signing, wallet or transaction-sending code.
- The tool list lives in `src/mcp-server.ts`. When you add or rename a tool, update the README (MCP Tools table and FAQ), `docs/mcp-server.md` and `server.json` in the same commit.
- Commit messages follow Conventional Commits (`type(scope): summary`). User-visible changes get a `CHANGELOG.md` entry.
- Keep `README.md` truthful: behavior, commands and variables in the docs must match the code.
- No TODO comments, stubs, placeholder data or commented-out code.
- Do not edit `.github/workflows/`.

## Where to raise things

- Bugs and feature requests: https://github.com/nirholas/pumpfun-claims-bot/issues
- Security: follow `SECURITY.md`, never a public issue.
