<div align="center">

# EEMX

**Your own team of AI agents, in a chat app.**

*The seed of infinite intelligence.*

[![Latest release](https://img.shields.io/github/v/release/emmxlabs/EMMX-releases?label=release&color=10b981)](https://github.com/emmxlabs/EMMX-releases/releases/latest)

[**Download for Windows**](https://github.com/emmxlabs/EMMX-releases/releases/latest/download/EEMX-setup.exe) &nbsp;·&nbsp; [**Download for macOS**](https://github.com/eemxlabs/eemx-desktop/releases/latest) &nbsp;·&nbsp; [All releases](https://github.com/emmxlabs/EMMX-releases/releases)

</div>

---

EEMX is a desktop app where every contact in the sidebar is a real AI agent, with its own personality,
model, computer and connected apps. Talk to them like contacts, watch them work, and approve what matters.
Your **Chief of Staff** leads the team.

## Download

| Platform | Installer | Status |
|---|---|---|
| Windows 10 / 11 (x64) | [EEMX-setup.exe](https://github.com/emmxlabs/EMMX-releases/releases/latest/download/EEMX-setup.exe) | Available (v0.1.7) |
| macOS, Apple silicon (M1 and later) | [Eemx-0.1.227-arm64.dmg](https://github.com/eemxlabs/eemx-desktop/releases/download/v0.1.227/Eemx-0.1.227-arm64.dmg) · [.zip](https://github.com/eemxlabs/eemx-desktop/releases/download/v0.1.227/Eemx-0.1.227-arm64.zip) | Available (v0.1.227) |
| macOS, Intel (x64) | [Eemx-0.1.227-x64.dmg](https://github.com/eemxlabs/eemx-desktop/releases/download/v0.1.227/Eemx-0.1.227-x64.dmg) · [.zip](https://github.com/eemxlabs/eemx-desktop/releases/download/v0.1.227/Eemx-0.1.227-x64.zip) | Available (v0.1.227) |
| Linux (x64, AppImage) | | Coming soon |
| iPhone / Android | Connects to your computer | Coming soon |

macOS builds are published at [eemxlabs/eemx-desktop](https://github.com/eemxlabs/eemx-desktop/releases/latest).
Not sure which Mac you have? Open the **Apple menu → About This Mac**: "Apple M1/M2/M3/M4" means Apple silicon, "Intel" means x64.

## Installation

### Windows

1. Download and run `EEMX-setup.exe`. It installs per user, in one click, with no administrator rights.
2. If Windows SmartScreen shows "unknown publisher", select **More info → Run anyway**.
   The installer is not yet code-signed.

### macOS

1. Download the `.dmg` for your Mac, open it, and drag **Eemx** into **Applications**.
2. The build is not yet signed. On first open, **right-click (or Control-click) the app and choose Open**,
   then confirm **Open**. After that it opens normally.

## Features

- **Chief of Staff.** One lead agent that plans the work, hands it to the right agents and reports back.
- **Studios.** Ready-made Studio agents (MidEarth, ProxPlay, IdleMine) that connect to their services and
  work only through your Chief.
- **Agent Network (A2A).** Connect with other EEMX Chiefs and let them work together over the open
  Agent2Agent protocol. Only Chiefs talk to each other; your other agents, files and keys stay private.
  See [Agent-to-Agent](#agent-to-agent-a2a).
- **Bring the AI you already have.** Codex, Claude Code, Gemini, Grok, Cursor, OpenCode, Cline, any
  OpenAI-compatible endpoint, or local models in Ollama and LM Studio. Pick a model per agent and switch
  mid-conversation; agents move to a backup model when a plan hits its limit.
- **A computer for every agent.** A cloud desktop, an isolated local VM, or this computer, with a live preview.
- **Agents ask before they act.** Commands, file edits and questions appear as Allow / Deny cards in chat.
- **Memory that stays.** Agents remember what they learn and pick up new skills, whichever model powers them.
- **Connected apps.** Gmail, Slack, GitHub, Notion and hundreds more; sign in once and every agent can use them.
- **Channels, triggers and routines.** Separate projects, schedules, webhooks and app events.
- **Voice and computer control.** Call an agent, tell it what you need, and watch it work on your screen.

## Platform architecture

EEMX is a reference architecture for building a multi-agent AI platform: **one control layer to manage
multiple AI agents and providers.** Its main engineering value is the combination of a unified agent
harness, provider-specific drivers, computer execution environments, tool integrations and
human-controlled permissions.

```
                 ┌──────────────────────────────────────────────┐
  You  ───────►  │  EEMX control layer (Chief of Staff)          │
  (approve /     │  orchestration · permissions · monitoring     │
   deny)         └───────┬──────────────┬──────────────┬─────────┘
                         │              │              │
              ┌──────────▼───┐  ┌───────▼──────┐  ┌────▼───────────────┐
              │ Agent harness│  │ Integrations │  │ Computers          │
              │ + provider   │  │ MCP · ACP ·  │  │ files · apps ·     │
              │   drivers    │  │ APIs · apps  │  │ browser · VM/cloud │
              └──────┬───────┘  └──────────────┘  └────────────────────┘
                     │
        Claude Code · Codex · Gemini · Grok · Cursor · local models ...
```

### Core layers

| # | Layer | What it does |
|---|---|---|
| 1 | **Unified agent orchestration** | Create agents, give each a role, model and workspace, and manage them from one place. |
| 2 | **Autonomous task execution** | Assign work, delegate subtasks between agents, monitor progress and collect results. |
| 3 | **Universal integration layer** | MCP, ACP, APIs and external application connectors. |
| 4 | **Computer and environment control** | Give agents controlled access to files, applications and execution environments. |
| 5 | **Governance and monitoring** | Permissions, execution history, audit logs and operational monitoring. |
| 6 | **Agent execution** | Local CLI processes and provider engines run each agent's turns. |

### What the system combines

- Multi-agent management and orchestration
- AI model and provider integration
- Agent-to-agent task delegation
- Computer and browser interaction
- Tool and application connectivity
- Human approval and permission management
- Real-time execution monitoring
- Persistent conversations and event records
- Scheduled and event-driven automation

The main value of EEMX is bringing multiple AI agents, models, tools and computer environments into one
unified management platform.

### What you can build on it

EEMX can serve as a technical foundation for:

- Agent-based operational workflows
- AI-driven application management
- Enterprise productivity automation
- Multi-agent research and analysis
- AI-powered software development
- Autonomous business process automation

## Agent-to-Agent (A2A)

EEMX speaks the open [A2A (Agent2Agent) protocol](https://a2a-protocol.org), so your Chief of Staff can
work with other EEMX Chiefs and with any A2A-compatible agent.

**Agent Network: Chief to Chief on your office network**

- **Find.** Open **Agent Network** and turn on **Discoverable**. EEMX searches your local network (including
  Tailscale) and lists the other Chiefs of Staff it finds, with Online / Offline status.
- **Connect.** Pick a Chief and connect. Both people see the same **security code**, compare it, and the
  other person approves. You can also pair by sharing a one-time link.
- **Work together.** Once connected, just ask your Chief, e.g. *"Ask Priya's Chief for the launch numbers."*
  Each Chief-to-Chief conversation runs in its own lane, so it never blocks your main chat.
- **Disconnect** at any time, on either PC.

**Private by design**

- **Only Chiefs talk.** Other installations reach your Chief of Staff and nothing else. Your other agents,
  Studios, files and keys are never exposed; your Chief decides what to share.
- **Encrypted, mutually authenticated link.** Each paired PC's key is pinned at pairing; if a PC's identity
  changes, EEMX flags it and will not talk to it until you reconnect on both sides.
- **Secrets are stripped.** Passwords, API keys, tokens and recovery phrases are cut out of everything that
  leaves your computer over A2A, even if an agent writes them.
- **Off until you turn it on.** The network listener runs only while Discoverable is on and you are signed in
  with an account that is allowed to use it.

**For developers: open A2A endpoint**

An account with access can turn on the A2A endpoint in Settings. EEMX then creates one bearer token, shown
only once.

| | |
|---|---|
| Agent card | `/.well-known/agent-card.json` (signed with this installation's key) |
| JSON-RPC | `/a2a` with `Authorization: Bearer <token>` |
| gRPC | port `8804`, when enabled |

Calls reach the Chief of Staff, which delegates to your other agents. Turns are queued fairly, and the app
answers "busy" when it is full instead of dropping work.

## Privacy

- **Stored on your computer.** Conversations, workspaces, memory, skills, automations, browser data and
  backups stay on the computer that runs EEMX, not on our servers.
- **Keys stay private.** Sign-ins and keys are kept in an encrypted Vault.
- **Usage analytics are optional and anonymous.** Turn them off in **Settings → General → Usage analytics**.

## Sign-in

Select **Sign in** in the app. Your browser opens the EEMX sign-in page, where you confirm your email with a
one-time code. The app and the website keep separate sessions, so signing out of one does not sign you out
of the other.

## Updates

EEMX checks for new versions and installs them automatically on restart: Windows builds update from this
repository, macOS builds from [eemxlabs/eemx-desktop](https://github.com/eemxlabs/eemx-desktop/releases).
Existing EMMX and XLabs installs on Windows update to EEMX the same way; your chats and settings stay where
they are.

## Release notes

Windows: [emmxlabs/EMMX-releases](https://github.com/emmxlabs/EMMX-releases/releases) · macOS: [eemxlabs/eemx-desktop](https://github.com/eemxlabs/eemx-desktop/releases)

---

© 2026 EEMX Labs.
