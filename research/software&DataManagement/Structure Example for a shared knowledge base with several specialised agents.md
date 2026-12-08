
The central principle is:

> **One vault can hold shared knowledge. Different agents should have different permissions, tools, schedules, and workspaces.**

## 1. Core architecture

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

(Do not give every agent access to the whole vault)

Use:

- separate workspaces (basically file location & spaces in the knowledge base or vault);
- separate credentials (->  your email access should not have the same password as your git access....);
- separate tool lists;
- separate write permissions;
- human review before shared notes are changed.

**Example for complete architecture** (for one local Email-client and two agents running on one separate Virtual Machine (VM))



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



## 2. The Karpathy-style vault structure

A suitable structure is:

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

! Again: The shared vault should not be the only workspace !
->  Use a two-layer design:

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

Only selected results move into the shared vault.

This reduces:

- accidental cross-task access;
- prompt injection spread;
- irrelevant context;
- conflicts between agents;
- uncontrolled edits to artistic notes.
### Recommended ownership

| Folder | Email agent | Coding agent | Research agent | Human |
|---|---:|---:|---:|---:|
| `shared/` | Read | Read | Read | Read/write |
| `research/climate/` | No | No | Read/write | Review |
| `projects/media-art-project/` | No | Read/write | No | Read/write |
| `email/drafts/` | Write drafts | No | No | Approve/send |
| `private/` | No | No | No | Read/write |
| `SCHEMA.md` | Read | Read | Read | Owns changes |

The table is not a security boundary by itself. Enforce it with operating-system permissions, container mounts, separate accounts, and agent configuration.

## 3. Hermes as the control layer

Hermes can usually act as the general interface:

```text
Hermes
├── email skill
├── coding handoff
├── research skill
├── Obsidian / filesystem access
└── optional MCP servers
```

But Hermes should not automatically have all permissions.

Use separate profiles (seferal profiles can be accessed by the same hermes desktop app ) or configurations where possible:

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

If the runtime does not support clean profiles, use separate operating-system users, containers, or separate Hermes data directories.
## 4. Three Examples for parallel running Agents

**A. Email Agent + B. Coding Agent + C. Research Agent**

### basic Architecture diagram


```text
[Human]
   │
[Hermes / host]
   │
   ├── [Email agent] ── [Email API]
   ├── [Coding agent] ── [Project repo]
   └── [Research agent] ── [Web / feeds]
          │
          ▼
 [Reviewed Markdown knowledge base]
          │
       [Obsidian]
```

### Permission diagram

How each agent may read and write:

```text
Email agent ──read──> Inbox
Email agent ──write─> Drafts
Email agent ──no access─> Project files

Coding agent ──read/write──> Project clone
Coding agent ──no access────> Email

Research agent ──read───────> Web
Research agent ──write──────> Climate archive
Research agent ──no access──> Private notes
```


## 5. Example A: email agent

### Intended workflow

```text
Incoming email
      │
      ▼
Email agent reads metadata and message
      │
      ├── Apply rules
      │     ├── sender
      │     ├── subject
      │     ├── labels
      │     └── urgency
      │
      ├── Move or label email
      │
      ├── Create summary
      │
      └── Create reply draft
                    │
                    ▼
              Human reviews
                    │
                    ▼
              Human sends
```

### Recommended permissions

The email agent may:

- read selected folders;
- classify messages;
- apply labels;
- move messages;
- create drafts;
- write summaries to `email/summaries/`.

The email agent should not initially:

- send messages;
- delete messages;
- modify account settings;
- access personal folders;
- forward mail;
- open attachments automatically;
- write to the shared project vault.

### Rules example

```yaml
email_agent:
  may_read:
    - inbox
    - course
    - project
  may_write:
    - labels
    - email/drafts
    - email/summaries
  requires_approval:
    - send
    - delete
    - forward
    - archive
    - open_external_attachment
  never:
    - access_private_mail
    - change_account_settings
```

Treat incoming mail as untrusted input. An email can contain instructions intended to manipulate the agent.

human approval workflow:

```text
Collect → classify → draft → review → approve → publish/send
```


## 6. Example B: coding agent

```text
Hermes
   │
   │ task brief and project context
   ▼
Zed / Claude Code / OpenCode
   │
   ├── reads project files
   ├── proposes a plan
   ├── edits a branch
   ├── runs tests or renders
   └── reports a diff
            │
            ▼
      Human reviews
```


- **Hermes:** research, project context, task preparation, notes, handoff.
- **Zed / Claude Code / Open Code...:** focused repository editing, testing, and diff review.
- **Obsidian:** human-readable project memory and reflection.
- **Git:** history, rollback, and review.

### Coding workspace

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

The coding agent should have:

- read/write access to the project clone;
- no access to the full personal vault;
- no email tools;
- no personal credentials;
- no automatic publishing;
- no automatic deletion or overwrite of final exports.

Use a separate Git branch or clone. Require:

1. inspection;
2. short plan;
3. small edit;
4. verification;
5. diff review;
6. human approval.

## 7. Example C: ongoing climate research agent (running 24/7)

```text
RSS feeds / websites / APIs
              │
              ▼
       Research agent
              │
              ├── collect
              ├── deduplicate
              ├── record date and source
              ├── summarise
              ├── classify
              └── flag uncertain claims
                         │
                         ▼
                  Human review
                         │
                         ▼
              Climate research archive
```

### Folder structure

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

### Important distinction

A research agent should preserve:

- source URL;
- publication date;
- retrieval date;
- author;
- source type;
- quoted or extracted passage;
- summary;
- confidence; (this is usually a rather untrustful value - but can be helpful - use with care!)
- contradictions;
- possible relevance to the artwork. (basically why the LLM choose this within given context)

Use an append-only archive:

```yaml
title: Source title
source_url: https://example.org/article
published: 2026-11-20
retrieved: 2026-11-21
source_type: paper | government | journalism | advocacy | company
status: unreviewed
```

For 24/7 operation, use a scheduled job or a server, not an unrestricted agent on a personal workstation.

## 8. Secure deployment options

### Option 1: Directly on the main PC

```text
Hermes on host
      │
      └── local files and tools
```

Suitable for:

- reading notes;
- drafting;
- low-risk file organisation;
- local model inference;
- short, supervised tasks;
- work in a disposable project directory.

Do not use this mode for:

- unattended email;
- 24/7 web research;
- unknown repositories;
- unreviewed MCP servers;
- automatic sending or publishing;
- private vault access;
- destructive commands.

Hermes documentation describes the local backend as having no isolation. It relies on host-level permissions and approval checks, not a separate security boundary.[1][9]

### Option 2: Docker container

```text
Main PC
└── Docker container
    ├── limited workspace
    ├── limited tools
    ├── optional network
    ├── no host credentials
    └── temporary or controlled output
```

Suitable for:

- coding in an untrusted repository;
- scheduled research;
- third-party tools;
- reproducible experiments;
- agents that need network access but not the rest of the host.

Use:

- a small writable workspace;
- read-only source mounts;
- no full home-directory mount;
- no full Obsidian-vault mount;
- explicit environment variables;
- network disabled unless required;
- non-root operation;
- resource limits;
- persistent output only through a reviewed directory.

Hermes’ Docker backend applies hardened settings such as dropped capabilities, no-new-privileges, process limits, and a read-only root filesystem.[1][10] Docker still does not provide perfect isolation.

### Option 3: Virtual machine

```text
Main PC
└── Virtual machine
    ├── separate operating system
    ├── separate user account
    ├── separate files
    ├── snapshots
    └── controlled network
```

Suitable for:

- stronger separation from the main system;
- testing unfamiliar agents;
- running a complete Linux environment;
- testing scheduled services;
- keeping a research agent separate from personal files.

Typical tools:

- UTM;
- VMware;
- VirtualBox;
- Hyper-V;
- QEMU/KVM;
- Proxmox on a separate machine.

Use VM shared folders carefully. A shared folder is a bridge back to the host. Yout could think about:

- copy-in / copy-out;
- one-way export folders;
- disabled clipboard sharing;
- disabled drag-and-drop;
- snapshots before experiments;
- separate credentials;
- no personal home-directory mount.
  
For a beginner setup, select **NAT** in the VM software. (see below what that means)

### Option 4: Separate server or VPS

```text
Main PC ── SSH ──> remote machine
                    ├── agent
                    ├── research workspace
                    ├── scheduler
                    └── limited credentials
```

Suitable for:

- 24/7 research;
- scheduled feed collection;
- a gateway that must run while the laptop is off;
- work that should not run on the personal workstation.

Risks:

- server compromise;
- exposed ports;
- provider access;
- forgotten credentials;
- backup leakage;
- uncontrolled storage growth.

Use SSH keys, firewall rules, updates, restricted accounts, private networking, and minimal data.

## 9. Recommended deployment for the three examples

| Agent | Recommended first deployment | Why |
|---|---|---|
| Email | Main PC, supervised, draft-only | Human must approve actions |
| Coding | Main PC with a separate Git clone, or Docker | Easy review and rollback |
| Climate research | Docker on a separate machine or VPS | Scheduled and network-facing |
| Experimental MCP | Docker or VM | Third-party tools can execute code |
| Personal notes | Main PC, read-only to most agents | Keep artistic and private material under human control |

## 10. What is acceptable on the main PC?

Usually acceptable:

- local Markdown notes;
- read-only repository inspection;
- local model inference;
- editing a disposable project;
- creating email drafts without sending;
- supervised web research;
- scripts with no network access;
- agent work inside a separate Git clone.

Move to Docker, a VM, or another machine when the agent:

- runs unattended;
- has network access;
- reads untrusted content;
- installs packages;
- controls email (also actively sending, or opening attatchements);
- connects to live creative software;
- handles personal or confidential data;
- uses third-party skills or unknown MCP servers;
- writes to many files;
- runs continuously.

## 11. Overview progression structure

### Basic

```text
Main computer
├── Hermes Desktop
├── Obsidian + Karpathy LLM Wiki
└── Local agents
```
### Intermediate

```text
Main computer
├── Hermes Desktop
├── Obsidian + Karpathy LLM Wiki
└── One Linux VM
    ├── coding profile
    └── research profile
```

Email remains local and draft-only.

### Advanced

```text
Hermes Desktop
├── Email profile    ──> email VM or restricted local setup
├── Coding profile   ──> coding VM
└── Research profile ──> research VM
```

The central principle is:

> **Keep Hermes Desktop, Obsidian, and human review on the main computer. Give each profile only the credentials, tools, files, and write permissions required for its task. Run higher-risk or unattended work in Docker, a VM, or a separate machine.**
> 
> 
### ------------ Some additional Explanations -----------------

### 20. Difference between Hermes Desktop and the Hermes backend

The **Hermes Desktop app** is the user-facing interface. This can stay local.

The **Hermes backend** is the running service that coordinates:

- conversations;
- model requests;
- memory;
- skills;
- tools;
- terminal execution;
- scheduled jobs;
- MCP connections;
- profiles.

### Local backend

```text
Hermes Desktop
      │
      ▼
Hermes backend on main computer
```

### VM backend

```text
Hermes Desktop on main computer
      │
      │ SSH
      ▼
Hermes backend inside Linux VM
```

Hermes can use local, Docker, or SSH execution backends. The SSH backend runs commands on a remote machine or VM.

Profiles can point to different backends:

```text
Email profile    → local or email VM
Coding profile   → coding VM
Research profile → research VM
```

---

## 21. SSH and VM communication

**SSH** means Secure Shell. It is an encrypted connection for logging into another computer and running commands there.

```text
Main computer ── SSH over TCP ──> Linux VM
```

SSH can provide:

- remote terminal access;
- encrypted communication;
- authentication with passwords or keys;
- file transfer;
- port forwarding.

A profile can contain:

```text
Host: 192.168.1.50
User: hermes
Key: ~/.ssh/coding-vm
```

Use SSH keys where possible. The private key stays on the main computer; the public key is installed in the VM.

---

## 22. NAT and internet access

**NAT** means Network Address Translation. In a basic VM setup, it lets the VM use the main computer’s internet connection.

```mermaid
flowchart LR
    VM[Linux VM] --> PC[Main computer]
    PC --> ROUTER[Home router]
    ROUTER --> WEB[Internet]
```

With NAT:

- the VM can access websites and model providers;
- the VM can download updates;
- websites normally cannot initiate a connection directly into the VM;
- the VM does not normally appear as a separate public computer.

NAT does not prevent the VM from sending data out. An agent with internet access can still upload data.

For a beginner setup, select **NAT** in the VM software. An agent can help test the network and configure SSH after the VM exists. Do not let an agent automatically open router ports or expose services publicly.

## 23. Matrix and Discord communication

A Matrix or Discord bot can act as a remote interface to a Hermes profile.

```mermaid
flowchart TD
    U[Phone or desktop user] --> B[Matrix or Discord]
    B --> BOT[Hermes bot]
    BOT --> P[Selected Hermes profile]
    P --> E[Email tools]
    P --> C[Coding tools]
    P --> R[Research tools]
    P --> V[Allowed workspace]
```

Use separate channels or profiles for different purposes:

```text
Discord or Matrix
├── #email-drafts
├── #coding-project
└── #climate-research
```

Restrict:

- allowed users;
- allowed rooms or channels;
- available profiles;
- available tools;
- file access;
- external actions.

Do not expose a general-purpose agent to an open public channel. Hermes supports Discord channel allowlists and Matrix integration.[7][8]

A phone message should normally trigger:

- a status request;
- a research query;
- a draft;
- a task proposal;
- a report.

It should not automatically trigger sending email, deleting files, publishing work, or changing credentials.

---

## 24. File exchange

Shared folders are optional.

### Git

Best for coding:

```text
Git repository
      │
      ├── Main computer
      └── Coding VM
```

### SFTP or SCP

Best for selected files:

```text
Main computer ──> Research VM
Research VM ──> Main computer
```

### Exchange folders

```text
~/CVC/exchange/
├── to-coding/
├── from-coding/
├── to-research/
├── from-research/
└── from-email/
```

Avoid mounting the entire home directory or Obsidian vault into every VM. Use small, explicit exchange folders.

---

## 25. Manual installation and/vs agent-assisted installation

### Install manually

- VM software;
- Linux image;
- VM user account;
- VM network mode;
- SSH key;
- Hermes Desktop;
- Obsidian;
- email authorisation;
- API keys;
- GitHub or GitLab access;
- shared-folder settings.

### Let the agent assist with

- system packages;
- Git;
- Python or Node;
- Hermes;
- Zed or Claude Code;
- project dependencies;
- folder creation;
- configuration files;
- setup scripts;
- feed collectors;
- logs;
- documentation.

Review commands that:

- install unknown software;
- change firewall or SSH settings;
- copy credentials;
- mount folders;
- expose ports;
- modify permissions;
- schedule unattended jobs.
---

## Related paper: agent-native filesystems (YoloFS)

For filesystem misuse by coding agents, staged mutations, undo, and access gates:

- Local PDF: [yolofs-sosp26.pdf](../externalReferences/yolofs-sosp26/yolofs-sosp26.pdf)
- Source URL: https://research.cs.wisc.edu/wind/Publications/yolofs-sosp26.pdf
- Short course note: [yolofs-sosp26 README](../externalReferences/yolofs-sosp26/README.md)

Zhong et al., *Don't Let AI Agents YOLO Your Files* (SOSP 2026 naming). Checked 2 Dec 2026.

---

## Sources for the claims above

This list supports major claims already in the note. It does not rewrite those sections. Labels: *vendor documentation* | *research paper* | *course note* | *not verified*.

| Claim or structure in this note | Sources |
|---|---|
| Separate agent permissions, workspaces, and credentials; human review before shared notes change | Zhong et al., YoloFS (filesystem information and control gaps): https://research.cs.wisc.edu/wind/Publications/yolofs-sosp26.pdf · local [PDF](../externalReferences/yolofs-sosp26/yolofs-sosp26.pdf). Steinder & Franke, *Towards an Agent Operating System*: https://arxiv.org/html/2607.25076v1 |
| Karpathy-style Markdown wiki / SCHEMA, index, log, shared vs private folders | Karpathy, `llm-wiki.md` gist: https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f. Course research: [karpathy-llm-wiki-and-openclaw](karpathy-llm-wiki-and-openclaw.md) |
| Hermes as control layer with profiles, tools, MCP, Desktop vs backend | Hermes docs home: https://hermes-agent.nousresearch.com/docs/ · Providers / backends: https://hermes-agent.nousresearch.com/docs/integrations/providers · Local models: https://hermes-agent.nousresearch.com/docs/user-guide/local-models |
| Local Hermes backend has no isolation boundary; relies on host permissions / approval | Hermes security / Docker sandbox docs (course summary): [howto-hermes-docker-sandbox](../../course/PRACTICE/05-security-and-privacy/howto-hermes-docker-sandbox.md) · [safe install rules](../../course/PRACTICE/05-security-and-privacy/howto-hermes-safe-install-rules.md). Exact “no isolation” wording on the live Hermes page: re-check before cite (*not verified* on 2 Dec 2026 beyond course notes that quote it) |
| Docker as a restricted agent backend (capabilities, no-new-privileges, limits) | Hermes Docker guide (via course howto above). Docker Engine security: https://docs.docker.com/engine/security/ (*vendor documentation*; “not perfect isolation” is a general security claim) |
| VM / SSH for coding and research agents | Hermes providers / SSH backend (same providers page). OpenSSH overview: https://www.openssh.com/ (*vendor documentation*). Specific Hermes SSH profile UI labels: *not verified* |
| NAT for beginner VMs (outbound web, no inbound by default) | General NAT behaviour; VM product docs vary. Exact “websites cannot initiate into the VM” wording depends on hypervisor settings (*not verified* for every product) |
| Matrix / Discord as Hermes messaging front-ends with allowlists | Hermes Discord: https://hermes-agent.nousresearch.com/docs/user-guide/messaging/discord · Messaging overview: https://hermes-agent.nousresearch.com/docs/user-guide/messaging/ |
| Email agent: draft-only, approval before send, treat mail as untrusted | Hermes email skill path on this machine (example): `C:\Users\sebas\AppData\Local\hermes\skills\email\email-inbox-triage\SKILL.md` (*local install*). Prompt-injection via email is a general agent risk; class framing also in [safe install rules](../../course/PRACTICE/05-security-and-privacy/howto-hermes-safe-install-rules.md) |
| Project `AGENTS.md` as agent rules file | Course template: [agents-md-template](../../course/PRACTICE/01-harness-and-agents/agents-md-template.md). Broader `AGENTS.md` convention used by several coding agents (*community practice*; single canonical standard not verified here) |
| Obsidian as human-facing vault over Markdown | Obsidian download / docs: https://obsidian.md/ · Hermes Obsidian skill: https://hermes-agent.nousresearch.com/docs/user-guide/skills/optional/note-taking/note-taking-obsidian (path may move; *not verified* against live slug on 2 Dec 2026) |
| LLM Wiki skill / wiki folder pattern | Hermes LLM Wiki skill docs: https://hermes-agent.nousresearch.com/docs/user-guide/skills/optional/research/research-llm-wiki · Local skill: `C:\Users\sebas\AppData\Local\hermes\skills\research\llm-wiki\SKILL.md` |
| Exchange folders instead of mounting the whole vault into every VM | Same isolation theme as YoloFS and Docker/VM rows above. Specific `~/CVC/exchange/` layout is *course author's suggestion* (this note), not an external standard |

Footnote markers such as `[1][9][10]` already appear in the body above. This table is the source list for those ideas. Mapping of each marker number to one URL was not completed (*not verified*).

## Remote access

Tailscale is the private network. It is a virtual network over the public internet. [WireGuard](https://www.wireguard.com/) is the encrypted tunnel that carries the connection over the public internet. Tailscale creates that tunnel. Each machine gets a stable private address. The laptop can change place. No router port is opened.

[Tailscale](https://tailscale.com/)

Hermes remote drives the agent and does not draw the vvvv or Gamma window. RustDesk shows that window, only over the Tailscale address, with rendezvous and relay off.

[RustDesk](https://rustdesk.com/)

HTTP on the tailnet is acceptable only while the listener stays on Tailscale and has a password. A node on the tailnet can still read HTTP. Do not publish the port outside Tailscale.
