---
name: minecraft-agent-harness-workflow
description: Develop, test, and maintain the minecraft-agent-harness repository (fork of yc-software/minecraft-agent-harness). Use when editing Mineflayer game tools, pi model sessions, agent lifecycle and config validation, Docker/E2B/local shell sandboxes, multi-agent mailbox comms, vision rendering, or patch-package patches in this Node.js 22.19+ harness.
---

# Minecraft Agent Harness Workflow

Develop and maintain `Kizuno18/minecraft-agent-harness` (fork of `yc-software/minecraft-agent-harness`), an ESM Node.js (`>=22.19`) harness that connects LLM sessions (`@earendil-works/pi-ai` and `@earendil-works/pi-coding-agent`) to Minecraft Java 1.21.6 via Mineflayer and per-agent shell sandboxes.

## Repository Layout and Remotes

- Default branch: `main` (upstream `yc-software/minecraft-agent-harness`).
- CLI entry point: `bin/minecraft-agent.js` -> `src/cli.js`, `src/config.js`, `src/startup.js`, `src/agent.js`.
- Core subsystems under `src/`:
  - `src/body/` (Mineflayer bot wrapper, chat guard, damage, oxygen, respawn, tick pacing).
  - `src/model/` (persistent sessions in `.agent-state/<name>/`, history, image guard, compatible endpoints).
  - `src/tools/` and `src/tools/game/` (movement, building, placement, crafting, combat, containers, gathering, workspace, and shell tools).
  - `src/sandbox/` and `src/shared-machine/` (Docker, E2B, and local shell execution).
  - `src/comms/` (multi-agent mailbox store and team plans) and `src/vision/` (optional experimental viewer).
- Patches: `patches/` applied automatically via `postinstall` (`patch-package`) for `mineflayer`, `mineflayer-pathfinder`, `mineflayer-collectblock`, `mineflayer-pvp`, and `protodef`.
- Examples and docs: `examples/bedwars/`, `examples/team.json`, and `docs/` (`architecture.md`, `configuration.md`, `tools.md`, `multi-agent.md`).

## Core Commands

Install dependencies and apply patches:

```bash
npm ci
```

Run the full CI check (ESLint, Prettier check, and all Node tests):

```bash
npm run check
```

Run individual checks or a single test file:

```bash
npm run lint
npm run format:check
npm test
node --test test/config.test.js
```

Run the local Paper 1.21.6 dev server (requires Java 21) and start an agent:

```bash
npm run server
npm start -- --objective "Gather wood and build a small shelter near spawn"
```

Install optional experimental vision dependencies only when testing `src/vision/`:

```bash
npm run vision:install
```

## Development Conventions

1. Branch off `main` using `feat/<topic>` or `fix/<topic>` and never push directly to `main`.
2. Validate all CLI and JSON configuration bounds strictly in `src/config.js`; for example, `fix/finite-duration-minutes` validates finite `durationMinutes` before constructing the deadline `Date`, covered by `test/config.test.js`.
3. Keep `test/fixtures/tool-definitions.json` in sync whenever adding or modifying tool schemas, and verify `test/tools/tool-definitions.test.js` passes.
4. Mirror every `src/<area>/` change with unit tests under `test/<area>/` without requiring live API keys or a live server.
5. Never commit `.env` or `.agent-state/` runtime directories.

## Pre-PR Verification

Before pushing or opening a PR:

- Run `npm run check` and confirm lint, formatting, and all `test/**/*.test.js` tests pass.
- Verify `patches/` still apply cleanly if dependencies changed.
