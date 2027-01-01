<div align="center">

# EEMX

**Your own team of AI agents, in a chat app.**

*The seed of infinite intelligence.*

[![Latest release](https://img.shields.io/github/v/release/emmxlabs/EMMX-releases?label=release&color=10b981)](https://github.com/emmxlabs/EMMX-releases/releases/latest)

[**Download for Windows**](https://github.com/emmxlabs/EMMX-releases/releases/latest/download/EEMX-setup.exe) &nbsp;·&nbsp; [All releases](https://github.com/emmxlabs/EMMX-releases/releases)

</div>

---

EEMX is a desktop app where every contact in the sidebar is a real AI agent, with its own personality,
model, computer and connected apps. Talk to them like contacts, watch them work, and approve what matters.
Your **Chief of Staff** leads the team.

## Download

| Platform | Installer | Status |
|---|---|---|
| Windows 10 / 11 (x64) | [EEMX-setup.exe](https://github.com/emmxlabs/EMMX-releases/releases/latest/download/EEMX-setup.exe) | Available |
| macOS 13+ (Apple silicon) | | Coming soon |
| Linux (x64, AppImage) | | Coming soon |
| iPhone / Android | Connects to your computer | Coming soon |

## Installation

1. Download and run `EEMX-setup.exe`. It installs per user, in one click, with no administrator rights.
2. If Windows SmartScreen shows "unknown publisher", select **More info → Run anyway**.
   The installer is not yet code-signed.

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

EEMX checks this repository for new versions and installs them automatically on restart. Existing EMMX and
XLabs installs update to EEMX the same way; your chats and settings stay where they are.

## Release notes

See [Releases](https://github.com/emmxlabs/EMMX-releases/releases).

---

© 2026 EEMX Labs.
