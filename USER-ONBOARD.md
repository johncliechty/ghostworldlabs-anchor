# Install & Setup Guide — Anchor (`v2.3.0` · Closed-Source Binary Distribution, Simplified 1-Click Google & Websites, Editable Skill Foundry & Agentic-CLI Onboarding)

## Ghost World Labs Free-Use License (`GHOST-WORLD-LABS-FREE-USE-EULA-v2` · Version 2.0)

**All rights reserved.** Not open source. Anchor is distributed as signed native binaries (`Anchor.exe` + `anchor-server.exe`) under `docs/GHOST-WORLD-LABS-FREE-USE-EULA-v2.md` (with permissive third-party notices in `THIRD-PARTY-NOTICES.txt`):
- **Free Use & Editable Skill Foundry Permitted:** Worldwide, royalty-free permission to execute official binaries for personal, academic/research, 501(c)(3), and internal staff work. Your own papers, code, data, and custom or modified plain-text skills in **Skill Foundry** (`/foundry`) belong 100% to you, survive updates, and may be voluntarily shared back to Homebase.
- **No Commercialization, No Reverse Engineering & No Core Modification:** Selling Anchor or its bundled skills, paid SaaS/Managed Mothership hosting, reverse engineering/decompiling binaries, or modifying Anchor itself is prohibited without **Separate Written Permission** from Ghost World Labs. Use **`✨ Request Feature`** on **Cave of Wonders** (`/high-seat`) to submit feature requests, UI polish ideas, or bug feedback.

---

## Recommended Collaborator Setup — Run Inside Your Agentic CLI (`claude`, `codex`, `agy`, or `grok`)

If you have at least one working, token-connected agentic CLI (**Claude Code `claude`**, **OpenAI Codex `codex`**, **Google Antigravity `agy`**, or **xAI `grok`**), open that CLI in a terminal and paste the onboarding prompt from `docs/COLLABORATOR-INVITE-EMAIL.txt`.

Your agent downloads the latest signed `Anchor.zip` release and drives **`anchor-server.exe onboard`** deterministically through 7 guided stages:
1. **Preflight & 30-Minute License Gate (`start-license-gate` + `poll-gate`):** Opens a local `127.0.0.1` one-time browser page (30-minute auto-extending TTL) so you can review and accept `GHOST-WORLD-LABS-FREE-USE-EULA-v2` into `Anchor/data/.anchor` without timing out your CLI session.
2. **Mother Ship & 20-Skill Install (`install-mothership`):** Installs `Anchor.exe` + `anchor-server.exe` (registering the local background startup `service`, Desktop shortcut with `anchor.ico`, and browser `favicon`; note: releases are Ed25519-signed via `release-signal.json` + Merkle manifests — if Windows SmartScreen prompts on first launch of `Anchor.exe`, click *More info -> Run anyway*), syncs all **20 Standing Foundry Skills** across `~/.claude/skills`, `~/.codex/skills`, `~/.agents/skills`, and `~/.gemini/antigravity/skills` while safely skipping any existing developer symlinks or NTFS junctions, and provisions `<DataRoot>/user-foundry/skills/`. (`anchor-onboard.cmd migrate-v1 --from-dir <Anchor-v1-backup> --json` also migrates `.anchor/`, `rnd_registry.json`, `friction/`, `rnd_jobs/`, `domains/`, `logs/`, and markdown files in one step.)
3. **Optional Tailscale Setup (`configure-tailscale`):** Sets up private WireGuard remote access if desired, or skips cleanly for local Mother Ship mode.
4. **Agent CLI Seats & Live Subscription Model Discovery (`probe-agents` + `save-agent-seats`):** Auto-detects your active CLI plus sibling CLIs (`claude`, `codex`, `agy`, `grok`), discovers the latest models on your subscription tier, and configures **Heavy vs. Light Variable-Strength** skill routing.
5. **Updates, Recovery & Collaborations (`register-collaborator`):** Sets your Display Name, Pseudonym (`did:anchor:<slug>`), and Steward Persona (`Aladdin`, `Jarvis`, or `Ecgberht`), enables Ed25519-signed binary updates (`core_sha256`, `exe_sha256`, `install_merkle_sha256`), writes your owner-only `.anchor/RECOVERY-KIT.md`, and generates a signed `[ANCHOR-COLLAB-REGISTER]` card.
6. **Optional 1-Click Google, Websites & Cloud Connections (`start-comms-gate` + `probe-resources`):** Sign in with a single click for **Google (Gmail + Calendar + Drive)** with zero API tokens, optionally allow **1-Click Steward Website Access**, or connect Outlook/Exchange, **Dropbox**, and **Box** via a `127.0.0.1` local OS Vault page — then simply direct your Stewards in chat to read, create, edit, or attach files, Docs, Sheets, and websites.
7. **Workspace Survey & Starter AI Cockpits (`survey-projects` + `provision-cockpits`):** Surveys your project folders, lets you confirm/rename/merge/split proposed projects in chat, provisions `Active` and `On Deck` AI Cockpits, and launches `Anchor.exe`.

---

## Editable Skill Foundry, Cave Feature Requests & Variable-Strength Skills

- **Create, Modify & Share Skills in `/foundry`:** Create brand-new skills (`+ New Skill`) or customize any skill's `SKILL.md`, `HUMAN.md`, references, and custom scripts (`✏ Customize Skill`) in `<DataRoot>/user-foundry/skills/`. Updates never overwrite your custom or forked skills, and **`🚀 Share to Homebase`** submits sanitized skill bundles into Homebase's `Aegis`-quarantined inbox.
- **Formal Feature Requests & Feedback (`✨ Request Feature`):** Click **`✨ Request Feature`** in the **Cave of Wonders** top bar to send sanitized feature requests, UI polish suggestions, or bug feedback directly to Ghost World Labs Homebase (opt-in only; default is no automatic sharing without your explicit click).
- **Variable-Strength Routing (`Heavy` vs. `Light / Standard`) & Setup (`⚙`):** Click the **Gear Icon (`⚙`)** (`/setup`) or any of the **4 Left-Rail CLI/Agent Tiles (`Claude`, `ChatGPT`, `Gemini`, `Grok`)** anytime to tune relative `Heavy` vs. `Light` model steps, effort levels, or email/provider credentials.
- **Package Roster Compatibility:** Supports Skills-only (`Package A`) and full Anchor + 20 Skills (`Package B`); author/legacy environments also support `python -m share_onboard` diagnostics.

---

## Clean Uninstall & Account Recovery

- **Uninstall (Windows):** Double-click **`Uninstall-Anchor.cmd`** inside `Anchor\` or run `Anchor.exe --uninstall` (preserves all of your own documents, projects, and `user-foundry` custom skills unless explicitly removed).
- **Self-Service Account & 2FA Recovery:** Open `/recover-account` inside Anchor (or run `anchor-server.exe onboard recover --display-name "<Name>" --pseudonym "<Pseudonym>" --email "<Email>" --json` from `.anchor/RECOVERY-KIT.md`).

---

## Rights

**All rights reserved.** Not licensed under MIT, Apache, or GPL (`not open source`). Free personal, academic, and internal use of official binaries under `GHOST-WORLD-LABS-FREE-USE-EULA-v2`; commercial resale, paid hosting, reverse engineering, or core modification requires Separate Written Permission from Ghost World Labs.
