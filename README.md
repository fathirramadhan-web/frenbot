<p align="center">
  <img src="docs/screenshot-curl-demo.jpg" width="160" alt="Frenbot">
</p>

# Frenbot

A Python-based tool for managing **Smartfren (MySF)** accounts via **Telegram Bot**, **Terminal CLI**, or **MCP Server** (for AI agent integration). Built on the Python 3.8+ standard library with zero required external frameworks, it supports automated quota monitoring (*auto-buy*) and automated session recovery (*auto re-login*).

---

## Table of Contents

- [Features](#features)
- [System Architecture](#system-architecture)
- [Core Workflows](#core-workflows)
  - [1. Authentication, Session Management, and Auto Re-login](#1-authentication-session-management-and-auto-re-login)
  - [2. Package Purchase (Pulsa & QRIS)](#2-package-purchase-pulsa--qris)
  - [3. Auto-Buy Monitor](#3-auto-buy-monitor)
  - [4. Smart Package Recommendations](#4-smart-package-recommendations)
- [Requirements & Installation](#requirements--installation)
- [Usage Modes](#usage-modes)
  - [Telegram Bot (`--bot`)](#telegram-bot---bot)
  - [Terminal CLI (`--cli`)](#terminal-cli---cli)
  - [MCP Server (`--mcp`)](#mcp-server---mcp)
- [Environment Configuration](#environment-configuration)
- [Deployment](#deployment)
- [Project Structure](#project-structure)
- [Security Notes](#security-notes)
- [Further Documentation](#further-documentation)
- [Disclaimer](#disclaimer)

---

## Features

- **SMS OTP Login & Shared Session**: Sessions (`session_id` valid for ~24 hours, `refresh_token` valid for ~30 days) are stored in `mysf_session.json` and shared across Bot, CLI, and MCP modes.
- **Account & Quota Overview**: Check phone number, pulsa balance, card active period, account status, active packages, and remaining internet, voice, and SMS quotas.
- **Full Package Catalog**: Browse personalized offers per number (with pagination and a 5-minute cache), web catalogs by category (`kuota`, `5g`, `roaming`), or enter a package code manually.
- **Pre-Purchase Package Details**: Inspect regular vs. discounted price, promo tags, validity period, benefits list, description, and T&C links before confirming a purchase.
- **Smart Recommendations**: Analyzes remaining quota and estimated days left on active data packages, gives a buy/wait verdict, and ranks the top 5 best-value packages (price per GB) along with online/QRIS vs. pulsa-only payment eligibility checks.
- **Package Purchasing (Pulsa & QRIS)**:
  - **QRIS** generates a PNG QR image (with EMVCo CRC16 validation and quiet-zone padding) and polls payment status automatically.
  - **Pulsa (`MCC`)** supports both the web payment aggregator and a direct fallback to `purchase-service` for pulsa-only packages.
- **Auto-Buy Monitor**: Periodically checks remaining internet quota in a background thread and automatically purchases a target package via pulsa when quota is depleted or falls below a configurable MB threshold.
- **Auto Re-login**: Automatically renews expired sessions via `refresh_token`, or requests a new OTP and captures incoming SMS via an HTTP webhook (`OtpListener`) once the refresh token expires.

---

## System Architecture

Frenbot follows a layered architecture separating user interfaces, Smartfren API client logic, background automation, and local state persistence.

```mermaid
flowchart TB
    subgraph Entry["Entry Point & Config"]
        FB["frenbot.py (--bot / --cli / --mcp)"]
        CFG["config.py (.env & env vars)"]
        FB --> CFG
    end

    subgraph Interfaces["Interface Layer"]
        BOT["bot.py + tg.py\n(Telegram Long Polling + Inline UI)"]
        CLI["cli.py\n(Interactive Terminal Menu)"]
        MCP["mcp.py\n(MCP JSON-RPC over stdio)"]
    end

    subgraph Background["Automation & Recovery"]
        AB["Auto-Buy Thread\n(Periodic Quota Monitor)"]
        WH["otpwebhook.py\n(OtpListener HTTP :8081 + auto_relogin)"]
    end

    subgraph Core["Smartfren Client Layer"]
        MYSF["mysf.py (MySFExt)\nCatalog, Recommendations, Purchase, Payment Polling"]
        CLIENT["mysf_client.py (MySFClient)\nOTP Auth, Refresh Token, JSON-RPC Info Service"]
        MYSF --> CLIENT
    end

    subgraph Storage["Local Persistence (gitignored)"]
        SESS[("mysf_session.json\nmdn, session_id, refresh_token")]
        STATE[("botstate.json\nWizard & Auto-Buy State")]
    end

    subgraph External["External Services"]
        TGAPI["Telegram Bot API"]
        SFPAS["custinfo.smartfren.com\n(/sfpas/registry/v4 & /purchase-service)"]
        INFOSVC["transactional-mysf.smartfren.com\n(/info-service/api)"]
        SFWEB["www.smartfren.com\n(/api/hello, /api/package-list, /payment/v2/api)"]
        SMSFWD["Phone / Router SMS Forwarder"]
    end

    FB --> BOT
    FB --> CLI
    FB --> MCP
    FB -.->|"When OTP_WEBHOOK_PORT is set"| WH

    BOT <--> TGAPI
    BOT <--> STATE
    BOT --> MYSF
    CLI --> MYSF
    MCP --> MYSF

    BOT --> AB
    CLI --> AB
    MCP --> AB
    AB --> MYSF
    AB -->|"Invalid session"| WH
    SMSFWD -->|"POST /api/otp"| WH
    WH --> CLIENT

    CLIENT <--> SESS
    CLIENT <--> SFPAS
    CLIENT <--> INFOSVC
    MYSF <--> SFWEB
    MYSF <--> SFPAS
```

### Components & Responsibilities

| Layer | File(s) | Responsibility |
| :--- | :--- | :--- |
| **Entry Point** | `frenbot.py`, `config.py` | Loads `.env` and environment variables (including `SESSION_JSON` injection for cloud deployments), optionally starts `OtpListener`, and dispatches to `--bot`, `--cli`, or `--mcp`. |
| **Interface — Telegram** | `bot.py`, `tg.py` | Minimal `urllib`-based Telegram Bot API client (`getUpdates` long polling, retries, uncompressed multipart document upload for QR codes). Enforces `ADMIN_ID`-only access and persists wizard/auto-buy state in `botstate.json`. |
| **Interface — CLI** | `cli.py` | Numbered interactive terminal menu (`0`–`8`). Reuses formatting helpers from `bot.py` (`fmt_profile`, `fmt_quota`, `fmt_offers`, `fmt_package_detail`, `fmt_recommendation`). |
| **Interface — MCP** | `mcp.py` | Model Context Protocol server (`2024-11-05`) communicating via JSON-RPC 2.0 over `stdin`/`stdout`, exposing 13 tools for AI agents. |
| **Domain & Payment** | `mysf.py` (`MySFExt`) | Subclasses `MySFClient` to provide personalized & web package catalogs, smart recommendations, structured package details, multi-path purchasing (Pulsa/QRIS), and payment status polling. |
| **Core API Client** | `mysf_client.py` (`MySFClient`) | Implements the MySF v7.58.0 app protocol: SMS OTP authentication, token refresh, and JSON-RPC calls to `info-service` with automatic refresh on `-100` invalid session errors. |
| **Webhook & Recovery** | `otpwebhook.py` | Multi-threaded HTTP server (`POST /api/otp`, `GET /health`) that accepts forwarded SMS payloads, extracts 4–6 digit OTP codes via regex, and drives `auto_relogin()` with a 2-minute cooldown. |

---

## Core Workflows

### 1. Authentication, Session Management, and Auto Re-login

A Smartfren session consists of a `session_id` (~24h TTL, sent via `Authorization: Session <session_id>`) and a `refresh_token` (~30d TTL, sent via `Authorization: Bearer <refresh_token>`).

```mermaid
sequenceDiagram
    participant U as User / Monitor
    participant C as MySFClient
    participant W as OtpListener (optional)
    participant SF as Smartfren Auth & API

    Note over U,SF: Initial Login
    U->>C: request_otp(mdn)
    C->>SF: POST /sfpas/registry/v4/signin/mdn/request
    SF-->>U: SMS containing OTP code
    U->>C: verify_otp(otp)
    C->>SF: POST /sfpas/registry/v4/signin/mdn/verify
    SF-->>C: session_id + refresh_token (saved to mysf_session.json)

    Note over U,SF: Data Requests & Auto-Refresh
    U->>C: sub_info() / active_plan() / offers()
    C->>SF: POST /info-service/api/... (Authorization: Session)
    alt Status -100 / Invalid Session
        C->>SF: POST /signin/refresh-token (Authorization: Bearer refresh_token)
        SF-->>C: New session_id
        C->>SF: Retry API request
    end

    Note over U,SF: Auto Re-login during Auto-Buy (if refresh fails)
    U->>W: auto_relogin(client, listener)
    W->>SF: POST /signin/mdn/request
    SF-->>W: SMS Forwarder POST /api/otp {from, body}
    W->>C: parse_otp() -> verify_otp(otp)
    C->>SF: POST /signin/mdn/verify
    SF-->>C: New active session -> Monitor resumes
```

- `_rpc()` also retries up to 2 times with a 2-second delay when `info-service` returns status `"1"` without data (commonly seen right after a fresh login while session propagation completes).
- `auto_relogin()` enforces a **2-minute cooldown** per phone number and waits up to **3 minutes** for an incoming OTP on the webhook before aborting.

### 2. Package Purchase (Pulsa & QRIS)

The purchase flow combines catalog lookup, web payment-option validation, and a direct app-API fallback for pulsa-exclusive packages:

```mermaid
flowchart TD
    A["Select Package (Offers / Recommendations / Web Catalog / Manual Code)"] --> B["Show Package Details (package_details)\nPrice, Discount, Validity, Benefits, T&C"]
    B --> C{"Select Payment Method"}
    C --> D["Check /api/hello + /payment/v2/api/payment-options"]

    D -->|"QRIS selected"| E{"Online payment supported?"}
    E -->|"No"| F["Reject: pulsa-only package"]
    E -->|"Yes"| G["User Confirms -> POST /payment/v2/api/payment-order"]
    G --> H["Validate QRIS CRC16 -> Render PNG (segno + quiet zone)"]
    H --> I["Send QR to Telegram / Output in CLI or MCP"]
    I --> J["poll_payment() thread every 5s (up to 120 tries)\nChecks ucms-ppob-status & payment-status"]

    D -->|"Pulsa (MCC) selected"| K["Check pulsa balance >= price (in Bot)"]
    K --> L{"Available in payment-options?"}
    L -->|"Yes"| M["POST /payment/v2/api/payment-order (MCC)\n-> poll_payment()"]
    L -->|"No (pulsa-only)"| N["Fallback: buy_by_balance()\nPOST /purchase-service/api/buy-package-by-balance"]
```

### 3. Auto-Buy Monitor

Auto-buy runs on a background daemon thread inside the active process (Bot, CLI, or MCP):

1. The user configures the **check interval** (minutes), **minimum quota threshold** (`threshold_mb`, where `0` triggers only when depleted), and **target package code**.
2. On every cycle, the monitor calls `active_plan()`.
3. If the session is rejected (`status != "0"`), it invokes `auto_relogin()`. If recovery succeeds, monitoring continues; otherwise, it stops and notifies the user.
4. `quota_mb()` sums all internet/data benefits (ignoring voice/SMS) across `resultMainBenefit` and `resultOtherBenefit` in MB.
5. When remaining quota is `<= threshold` (or `None` when depleted), it automatically calls `buy_package(code, "MCC")` using pulsa and sends a status notification.
6. In **Telegram Bot** mode, settings and active status (`auto_active`, `auto_int`, `auto_thresh`, `auto_code`) are persisted in `botstate.json`, allowing the monitor to resume automatically on restart.

### 4. Smart Package Recommendations

`MySFExt.recommend()` evaluates current account usage and finds the most cost-effective packages:

1. Fetches available packages via `offers()` (falling back to the web catalog if empty), along with `active_plan()` and `sub_info()`.
2. Calculates remaining data (`sisa_gb`) and estimates `days_left` from the nearest active data package expiration date (excluding card-validity entries such as `1on+`).
3. Generates a heuristic **verdict**:
   - `sisa_gb < 5` or `days_left <= 3` → buy a package soon.
   - `sisa_gb >= 20` and (`days_left >= 14` or none) → plenty of quota left; no need to buy yet.
   - Otherwise → enough for a few days; consider buying before it runs out.
4. Computes `price / GB` for every package listing GB benefits, picks the top 5 lowest-cost-per-GB options, and checks `online_pay` eligibility via `/payment/v2/api/payment-options` so users immediately know whether each package supports QRIS/e-wallet or requires pulsa.

---

## Requirements & Installation

- **Python 3.8+** (all core modules use the Python standard library only).
- **Active Smartfren number** for initial SMS OTP login.
- **Telegram Bot Token & User ID** (only required for `--bot` mode).
- **Optional dependencies**:
  - `segno` (`pip install segno` or `pip install -r requirements.txt`) to render QRIS codes as PNG images; without it, QRIS is returned as a text string.
  - `Pillow` (`pip install pillow`) to add a white quiet-zone margin around downloaded QR images for better scanner compatibility.

```bash
git clone https://github.com/fathirramadhan-web/frenbot.git
cd frenbot
cp .env.example .env              # fill in BOT_TOKEN & ADMIN_ID if using bot mode
pip install -r requirements.txt   # optional: installs segno for QRIS images
python frenbot.py --cli
```

First-time login via CLI: select menu option `6` (**Login**), enter your Smartfren number (e.g. `0881xxxxxxxx`), and enter the SMS OTP code. The session is saved to `mysf_session.json` (gitignored) and automatically shared with `--bot` and `--mcp` modes.

---

## Usage Modes

```bash
python frenbot.py --bot   # Start the Telegram Bot
python frenbot.py --cli   # Start the interactive terminal menu
python frenbot.py --mcp   # Start the MCP server (stdio) for AI agents
```

> **Note**: `mysf_client.py` can also be invoked standalone as a quick CLI utility (`python mysf_client.py info`, `login <number>`, `otp <code>`, `refresh`, `raw <method>`).

### Telegram Bot (`--bot`)

1. Create a bot via `@BotFather` (`/newbot`) and copy the token.
2. Find your Telegram user ID (e.g. via `@userinfobot`).
3. Configure `.env`:
   ```env
   BOT_TOKEN=your_botfather_token
   ADMIN_ID=your_telegram_user_id
   ```
4. Run `python frenbot.py --bot` and send `/start` to your bot.

**Registered Telegram Commands**:
- `/start` — Main menu / show profile if logged in
- `/profil` — Pulsa balance, card validity, number status
- `/kuota` — Remaining internet, voice, SMS quotas and active packages
- `/paket` — Paginated package catalog (10 per page) + Web Catalog + Manual Code
- `/rekomendasi` — Quota analysis + top 5 best-value packages
- `/beli CODE` — Quick purchase by package code
- `/autobuy` — Setup / status / stop auto-buy wizard
- `/refresh` — Reload profile
- `/login` — Log in via SMS OTP
- `/logout` — Clear stored session and bot state
- `/bantuan` — List available commands

The bot responds strictly to `ADMIN_ID`; messages and callback queries from any other user are silently ignored.

### Terminal CLI (`--cli`)

Provides a numbered interactive menu (`1`–`8`, and `0` to exit):
1. Profile (pulsa, active period)
2. Check quota
3. Package list
4. Buy package (view details -> choose `pulsa`/`qris` -> confirm `y/n`)
5. Auto-buy (configure interval, MB threshold, package code / check status / stop)
6. Login
7. Logout
8. Package recommendations (quota analysis + best value)

See [docs/cli.md](docs/cli.md) for more details.

### MCP Server (`--mcp`)

Runs a JSON-RPC 2.0 MCP server over `stdio` so AI agents (Claude Desktop, `mcporter`, or other MCP clients) can manage your Smartfren account.

Example MCP client configuration:

```json
{
  "mcpServers": {
    "frenbot": {
      "command": "python",
      "args": ["/path/to/frenbot/frenbot.py", "--mcp"]
    }
  }
}
```

**Available Tools (13 total)**:
- **Authentication**: `login`, `submit_otp`, `logout`
- **Account & Quota**: `get_profile`, `get_quota`
- **Catalog & Purchasing**: `get_recommended_offers`, `get_recommendations`, `get_web_catalog`, `get_package_details`, `buy_package`
- **Automation**: `start_auto_buy`, `auto_buy_status`, `stop_auto_buy`

See [docs/mcp-server.md](docs/mcp-server.md) and [frenbot-skills/SKILL.md](frenbot-skills/SKILL.md) for agent usage guidelines and quick tests.

---

## Environment Configuration

Variables can be defined in `.env` at the repository root or exported as system environment variables (system environment variables override `.env`):

| Variable | Required | Description |
| :--- | :--- | :--- |
| `BOT_TOKEN` | Yes (`--bot` mode) | Telegram bot token from `@BotFather`. |
| `ADMIN_ID` | Yes (`--bot` mode) | Admin Telegram user ID. All other users are ignored. |
| `OTP_WEBHOOK_PORT` | Optional | HTTP port for the OTP auto re-login webhook listener (e.g. `8081`). |
| `OTP_WEBHOOK_SECRET` | Optional | Shared secret checked against the `X-Webhook-Secret` header on `POST /api/otp`. |
| `PORT` | Optional (Cloud) | Fallback HTTP listener port if `OTP_WEBHOOK_PORT` is unset (used by cloud hosts like Render). |
| `SESSION_JSON` | Optional (Cloud) | Raw JSON contents of `mysf_session.json` injected at startup for ephemeral/container hosts. |

---

## Deployment

Ready-to-use deployment setups are included in the repository:

- **Android (Termux)**: Uses `termux-wake-lock` so the long-polling Python process stays alive even when the screen turns off—no public IP or port forwarding required. See [deploy/termux/README.md](deploy/termux/README.md), [deploy/termux/setup.sh](deploy/termux/setup.sh), and [deploy/termux/run.sh](deploy/termux/run.sh).
- **Windows Autostart**: Batch script at [deploy/windows/autostart.bat](deploy/windows/autostart.bat) to launch `--bot` mode and append logs to `bot.log`.
- **Cloud (Render)**: Blueprint in [render.yaml](render.yaml) configured to run `python frenbot.py --bot` as a web service (automatically binds the HTTP listener to `PORT` for `GET /health` and `/api/otp`).

---

## Project Structure

```text
frenbot/
├── frenbot.py                  # Main entry point (--bot / --cli / --mcp)
├── config.py                   # .env and environment variable loader
├── bot.py                      # Telegram Bot handler (admin-only, inline UI, auto-buy)
├── tg.py                       # Minimal Telegram Bot API client (stdlib, retry, multipart)
├── cli.py                      # Interactive terminal menu interface
├── mcp.py                      # JSON-RPC MCP server over stdio
├── mysf.py                     # MySFExt: catalogs, recommendations, details, purchase, polling
├── mysf_client.py              # MySFClient: OTP auth, refresh token, JSON-RPC info-service
├── otpwebhook.py               # OTP webhook HTTP server (/api/otp, /health) & auto_relogin
├── requirements.txt            # Optional dependency (segno)
├── render.yaml                 # Render cloud deployment blueprint
├── .env.example                # Environment configuration template
├── deploy/
│   ├── termux/                 # Android Termux installer, runner & Termux:Boot guide
│   └── windows/                # Windows autostart batch script
├── docs/
│   ├── telegram-bot.md         # Telegram Bot guide
│   ├── cli.md                  # CLI mode guide
│   ├── mcp-server.md           # MCP Server & tool reference
│   ├── auto-relogin.md         # SMS forwarder & OTP webhook setup guide
│   └── screenshot-curl-demo.jpg
└── frenbot-skills/
    └── SKILL.md                # AI agent skill definition (frenbot-mcp)
```

> Runtime files generated locally and excluded via `.gitignore`: `.env`, `mysf_session.json`, `botstate.json`, and `*.log`.

---

## Security Notes

- **Protect Credentials**: `.env`, `mysf_session.json`, and `botstate.json` contain active tokens/credentials and are gitignored. Never commit or share these files.
- **Admin-Only Access**: In Telegram Bot mode, messages and button callbacks from any user ID other than `ADMIN_ID` are ignored.
- **Real-Money Transactions**: Package purchases spend real pulsa balance or generate real QRIS charges. Always verify the package price and details before confirming.
- **Auto-Buy Uses Pulsa**: The auto-buy monitor always purchases via pulsa (`MCC`). Ensure sufficient pulsa balance before enabling it.

---

## Further Documentation

- [Telegram Bot Guide](docs/telegram-bot.md)
- [CLI Mode Guide](docs/cli.md)
- [MCP Server Guide](docs/mcp-server.md)
- [Auto Re-login (OTP Webhook) Guide](docs/auto-relogin.md)
- [Android Termux Deployment Guide](deploy/termux/README.md)
- [AI Agent Skill (`frenbot-mcp`)](frenbot-skills/SKILL.md)

---

## Disclaimer

This project is an unofficial tool that interacts with Smartfren MySF services for personal automation purposes, using standard HTTP interactions similar to those made by the official app. It is not affiliated with Smartfren or XLSMART.

Automation is subject to Smartfren/XLSMART Terms of Service. Purchases use real money. This project is intended for educational and personal use on your own account only. Use at your own risk.
