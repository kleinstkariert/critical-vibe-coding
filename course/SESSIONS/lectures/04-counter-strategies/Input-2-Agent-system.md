---
title: Session 04. Input 2. A small agent system
session: 4
format: obsidian-slides
slot: 15 minutes
css: cvc-slides
status: current
canonical: true
---

# One vault, different agents

One vault can hold shared knowledge. Different agents should have different permissions, tools, schedules, and workspaces.

- Email agent: email tools, mail workspace
- Coding agent: project tools, project workspace
- Research agent: web/search tools, research workspace

Notes: [Input-2-Agent-system-speaker-notes.md](Input-2-Agent-system-speaker-notes.md)

---

# Core architecture

```text
                         HUMAN
                           │
          ┌────────────────┼────────────────┐───────────────────┐
          │                │                │                   │
      Email agent      Coding agent     Research agent          │
          │                │                │                   │
     Email tools      Project tools     Web/search tools        │
          │                │                │                   │ 
     Mail workspace   Project workspace  Research workspace     │
          │                │                │                   │
          └────────────────┴────────────────┘───────────────────┘
                           │
                    Shared knowledge base
                    Obsidian / Markdown
```

---

# Separate access

Use:

- separate workspaces
- separate credentials
- separate tool lists
- separate write permissions
- human review before shared notes are changed

Email access should not have the same password as Git access.

---

# Complete architecture

```mermaid
graph TD
    H[Human] --> HD[Hermes Desktop]
    H --> O[Obsidian]
    O --> W[LLM Wiki]

    HD --> EP[Email Profile]
    HD --> CP[Coding Profile]
    HD --> RP[Research Profile]

    EP --> E[Email Agent]
    CP --> C[Coding Agent]
    RP --> R[Research Agent]

    E --> EW[Email Workspace]
    E --> EA[Email API]
    E --> EXE[Email Exchange]

    C --> CW[Coding Workspace]
    C --> G[Git Repository]
    C --> EXC[Coding Exchange]

    R --> RW[Research Workspace]
    R --> WEB[Web and Feeds]
    R --> EXR[Research Exchange]

    EXE --> W
    EXC --> W
    EXR --> W

    CP --> VM[Linux VM]
    RP --> VM

    VM --> CW
    VM --> RW

    E --> EC[Email Credentials]
    C --> GC[Git Credentials]
    R --> RC[Research Credentials]

    HD --> BOT[Matrix or Discord Bot]
    BOT --> EP
    BOT --> CP
    BOT --> RP
```

---

# Karpathy-style vault

```text
CVC-Vault/
├── SCHEMA.md
├── index.md
├── log.md
│
├── shared/
│   ├── concepts/
│   ├── references/
│   ├── decisions/
│   └── project-context/
│
├── research/
│   ├── climate/
│   │   ├── raw/
│   │   ├── sources/
│   │   ├── entities/
│   │   ├── concepts/
│   │   ├── synthesis/
│   │   └── index.md
│   └── inbox/
│
├── projects/
│   └── media-art-project/
│       ├── README.md
│       ├── AGENTS.md
│       ├── source/
│       ├── code/
│       ├── assets/
│       ├── tests/
│       ├── exports/
│       └── notes/
│
├── email/
│   ├── drafts/
│   ├── summaries/
│   ├── rules.md
│   └── log.md
│
└── private/
    ├── journal/
    └── personal/
```

---

# Two-layer design

```text
Agent-specific workspace
        │
        │ reviewed outputs only
        ▼
Shared knowledge base
        │
        ▼
Obsidian for human reading, editing, and discussion
```

---

# What this reduces

- accidental cross-task access
- prompt injection spread
- irrelevant context
- conflicts between agents
- uncontrolled edits to artistic notes

---

# Recommended ownership

| Folder | Email agent | Coding agent | Research agent | Human |
|---|---:|---:|---:|---:|
| `shared/` | Read | Read | Read | Read/write |
| `research/climate/` | No | No | Read/write | Review |
| `projects/media-art-project/` | No | Read/write | No | Read/write |
| `email/drafts/` | Write drafts | No | No | Approve/send |
| `private/` | No | No | No | Read/write |
| `SCHEMA.md` | Read | Read | Read | Owns changes |

---

# Hermes as the control layer

```text
Hermes
├── email skill
├── coding handoff
├── research skill
├── Obsidian / filesystem access
└── optional MCP servers
```

---

# Hermes profiles

```text
Hermes profile: email
- email tools
- email workspace
- draft creation
- no project files

Hermes profile: coding
- project folder
- terminal
- Git
- tests
- no email tools

Hermes profile: research
- browser / feeds
- climate workspace
- append-only archive
- no email sending
```

---

# Email agent

May read selected folders, classify messages, apply labels, move messages, and create drafts.

Writes summaries to `email/summaries/`.

Should not initially send, delete, change account settings, access personal folders, forward mail, open attachments automatically, or write to the shared project vault.

Keeps the mail workspace and email credentials.

Human reviews. Human sends.

---

# Coding agent

Hermes prepares the task brief and project context.

Zed, Claude Code, or Open Code read the project, propose a plan, edit a branch, run tests or renders, and report a diff.

Read/write access to the project clone. No full personal vault. No email tools. No personal credentials. No automatic publishing. No automatic deletion or overwrite of final exports.

Keeps the project workspace and Git credentials.

Human reviews the diff.

---

# Coding workspace

```text
media-art-project/
├── AGENTS.md
├── src/
├── patches/
├── scripts/
├── assets/
├── tests/
├── renders/
└── notes/
```

---

# Research agent

Reads RSS feeds, websites, and APIs.

Collects, deduplicates, records date and source, summarises, classifies, and flags uncertain claims.

Writes the climate archive. No access to private notes.

Keeps the research workspace, research credentials, and an append-only archive.

Human review before the archive.

For 24/7 operation, use a scheduled job or a server, not an unrestricted agent on a personal workstation.

---

# Climate folder

```text
research/climate/
├── raw/
│   ├── 2026-11-20-source-a.md
│   └── 2026-11-20-source-b.md
├── sources/
├── entities/
├── concepts/
├── synthesis/
├── unresolved/
├── index.md
└── log.md
```

---

# Deployment: main PC

```text
Hermes on host
      │
      └── local files and tools
```

---

# Deployment: Docker

```text
Main PC
└── Docker container
    ├── limited workspace
    ├── limited tools
    ├── optional network
    ├── no host credentials
    └── temporary or controlled output
```

---

# Deployment: virtual machine

```text
Main PC
└── Virtual machine
    ├── separate operating system
    ├── separate user account
    ├── separate files
    ├── snapshots
    └── controlled network
```

---

# Deployment: server or VPS

```text
Main PC ── SSH ──> remote machine
                    ├── agent
                    ├── research workspace
                    ├── scheduler
                    └── limited credentials
```

---

# Recommended deployment

| Agent | Recommended first deployment | Why |
|---|---|---|
| Email | Main PC, supervised, draft-only | Human must approve actions |
| Coding | Main PC with a separate Git clone, or Docker | Easy review and rollback |
| Climate research | Docker on a separate machine or VPS | Scheduled and network-facing |
| Experimental MCP | Docker or VM | Third-party tools can execute code |
| Personal notes | Main PC, read-only to most agents | Keep artistic and private material under human control |

---

# Progression: basic

```text
Main computer
├── Hermes Desktop
├── Obsidian + Karpathy LLM Wiki
└── Local agents
```

---

# Progression: intermediate

```text
Main computer
├── Hermes Desktop
├── Obsidian + Karpathy LLM Wiki
└── One Linux VM
    ├── coding profile
    └── research profile
```

---

# Progression: advanced

```text
Hermes Desktop
├── Email profile    ──> email VM or restricted local setup
├── Coding profile   ──> coding VM
└── Research profile ──> research VM
```

---

# Local backend

```text
Hermes Desktop
      │
      ▼
Hermes backend on main computer
```

---

# VM backend

```text
Hermes Desktop on main computer
      │
      │ SSH
      ▼
Hermes backend inside Linux VM
```

---

# Profile backends

```text
Email profile    → local or email VM
Coding profile   → coding VM
Research profile → research VM
```

---

# SSH

```text
Main computer ── SSH over TCP ──> Linux VM
```

---

# NAT

```mermaid
flowchart LR
    VM[Linux VM] --> PC[Main computer]
    PC --> ROUTER[Home router]
    ROUTER --> WEB[Internet]
```

---

# Git exchange

```text
Git repository
      │
      ├── Main computer
      └── Coding VM
```

---

# SFTP or SCP

```text
Main computer ──> Research VM
Research VM ──> Main computer
```

---

# Exchange folders

```text
~/CVC/exchange/
├── to-coding/
├── from-coding/
├── to-research/
├── from-research/
└── from-email/
```

---

# Tailscale

Tailscale is the private network. It is a virtual network over the public internet.

[Tailscale](https://tailscale.com/)

---

# Hermes remote and RustDesk

Hermes remote drives the agent. It does not draw the vvvv or Gamma window.

RustDesk shows that window, only over the Tailscale address, with rendezvous and relay off.

[RustDesk](https://rustdesk.com/)

[research/software&DataManagement/Structure Example for a shared knowledge base with several specialised agents.md](../../../../research/software%26DataManagement/Structure%20Example%20for%20a%20shared%20knowledge%20base%20with%20several%20specialised%20agents.md)
