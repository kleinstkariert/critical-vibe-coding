
# Agent Setups with Hermes, Obsidian, and the Karpathy LLM Wiki

This manual describes a practical setup for several specialised agents using:

- **Hermes** as the agent interface and runtime;
- **Obsidian** as the human-facing interface;
- the **Karpathy LLM Wiki pattern** as the knowledge-base structure;
- local execution, Docker, or virtual machines;
- separate Hermes profiles for different tasks.

The examples use:

1. an email agent;
2. a coding agent;
3. a research agent;
4. an optional Matrix or Discord chat interface.

---

## 1. The complete architecture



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



### Main access rules

| Component          | Access                                          |
| ------------------ | ----------------------------------------------- |
| Email agent        | Email API, email workspace, email credentials   |
| Coding agent       | Project workspace, Git, coding tools            |
| Research agent     | Web, feeds, research workspace                  |
| Obsidian           | Human-readable knowledge base                   |
| Shared knowledge   | Reviewed or intentionally shared results        |
| Private notes      | Human only by default                           |
| Matrix/Discord bot | Selected Hermes profile or gateway              |
| Hosted model       | Only when explicitly configured                 |
| Local model        | Runs on the selected computer, VM, or container |

The same user interface can manage separate Hermes profiles. Each profile can have its own configuration, API keys, memory, sessions, skills, and gateway state.[1][2]

---

## 3. The Karpathy LLM Wiki and Obsidian

The **Karpathy LLM Wiki** is a pattern for building and maintaining a Markdown-based knowledge base with an LLM.

Obsidian is used to read, navigate, edit, and visualise the Markdown files.

```text
Obsidian
    │
    ▼
Markdown vault
    │
    ▼
Karpathy LLM Wiki structure
    │
    ▼
Hermes profiles and agents
```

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
├── email/
│   ├── drafts/
│   ├── summaries/
│   ├── rules.md
│   └── log.md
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
├── research/
│   └── climate/
│       ├── raw/
│       ├── sources/
│       ├── entities/
│       ├── concepts/
│       ├── synthesis/
│       ├── unresolved/
│       └── log.md
│
└── private/
    ├── journal/
    └── personal/
```

Keep temporary and agent-specific files outside the main vault where possible:

```text
~/Agents/
├── email-agent/
├── coding-agent/
└── climate-agent/
```

The shared vault should contain human-readable and intentionally shared material. Agent workspaces can contain caches, raw data, drafts, temporary files, and automated logs.

---

## 4. Separation levels

### Level 1: Everything local

```mermaid
flowchart TD
    H[Human] --> HD[Hermes Desktop]
    HD --> E[Email agent]
    HD --> C[Coding agent]
    HD --> R[Research agent]
    E --> EM[Email API]
    C --> PR[Git repository]
    R --> WEB[Web and feeds]
    E --> V[Obsidian vault]
    C --> V
    R --> V
```

#### Advantages

- simplest setup;
- fast interaction;
- no VM or container maintenance;
- local models can run locally;
- useful for supervised tasks.

#### Disadvantages

- agents run close to the host system;
- workspaces and credentials can be mixed accidentally;
- unattended agents are riskier;
- untrusted code runs directly on the main computer.

Use local execution for:

- drafting;
- read-only inspection;
- supervised coding;
- local model experiments;
- email classification and draft creation;
- low-risk file organisation.

The Hermes local backend is intended for trusted tasks and does not provide a separate isolation boundary.

---

### Level 2: Docker

```mermaid
flowchart TD
    HD[Hermes Desktop] --> P[Hermes profile]
    P --> D[Docker container]
    D --> W[Limited workspace]
    D --> T[Selected tools]
    D --> M[Local model or hosted model]
    D --> X[Controlled output]
    X --> V[Obsidian vault]
```

Docker runs the agent inside a restricted container rather than directly on the host.

#### Advantages

- lighter than a full VM;
- repeatable setup;
- limited file access;
- suitable for testing tools or code;
- useful for scheduled research.

#### Disadvantages

- unfamiliar file and permission model;
- requires Docker installation and configuration;
- shared folders can reduce isolation;
- container networking still needs to be understood;
- less visually intuitive than a separate operating system.

Use Docker when reproducibility and limited access matter, but a full VM would be unnecessary.

Hermes supports Docker as an execution backend and can configure shared or isolated containers for profiles.

---

### Level 3: One Linux (or Win) VM

```mermaid
flowchart TD
    H[Human] --> HD[Hermes Desktop]
    HD --> P1[Coding profile]
    HD --> P2[Research profile]
    P1 --> SSH1[SSH]
    P2 --> SSH2[SSH]
    SSH1 --> VM[Linux VM]
    SSH2 --> VM
    VM --> C[Coding workspace]
    VM --> R[Research workspace]
    VM --> M[Local model or hosted model]
    C --> PR[Git repository]
    R --> WEB[Web and feeds]
    C --> EX[Exchange folder]
    R --> EX
    EX --> V[Reviewed Obsidian vault]
```

#### Advantages

- familiar separate operating system;
- clearer separation from the main computer;
- snapshots and rollback;
- suitable for Linux tools and scheduled jobs;
- useful for coding and research.

#### Disadvantages

- more RAM, CPU, and storage;
- requires a Linux (or Win) installation;
- SSH and networking need initial setup;
- shared folders can weaken isolation;
- VM software and Linux require updates.

One Linux VM is a good general-purpose setup for coding and research.

---

### Level 4: Separate VMs

```mermaid
flowchart TD
    HD[Hermes Desktop]
    HD --> E[Email profile]
    HD --> C[Coding profile]
    HD --> R[Research profile]

    E --> EV[Email VM]
    C --> CV[Coding VM]
    R --> RV[Research VM]

    EV --> EM[Email API]
    CV --> PR[Git repository]
    RV --> WEB[Web and feeds]

    EV --> EX[Email exchange]
    CV --> EX[Code exchange]
    RV --> EX[Research exchange]

    EX --> V[Reviewed Obsidian vault]
```

#### Advantages

- strongest separation between tasks;
- separate operating systems and users;
- independent credentials and tools;
- independent snapshots;
- suitable for long-running or higher-risk agents.

#### Disadvantages

- more setup and maintenance;
- higher resource use;
- more updates and backups;
- more complex file exchange.

Most setups do not need three VMs. One VM with separate Hermes profiles is usually enough for an initial system.

---

## 5. Hermes Desktop and the Hermes backend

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

## 6. SSH and VM communication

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

## 7. NAT and internet access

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


---

## 8. Email agent

The email agent can run locally, in its own VM, or in the shared research/coding VM. For a simple setup, keep it local and restrict it to draft creation.

```mermaid
flowchart TD
    H[Human] --> E[Email agent]
    E --> API[Email API]
    E --> L[Classify and label]
    E --> D[Create draft]
    D --> R[Human review]
    R --> S[Human sends]
    E --> W[Email workspace]
    W --> V[Obsidian email summaries]
```

Recommended permissions:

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
  never:
    - change_account_settings
    - access_private_mail
```

Use:

- a test or delegated mailbox during development;
- OAuth or an app-specific token;
- selected folders or sender allowlists;
- draft-only operation initially;
- no delete or forward capability;
- explicit approval before sending;
- action logs;
- separate email credentials.

Do not rely only on an instruction saying “never send email.” Use:

```text
Restricted credential
        +
Limited email tools
        +
Hermes approval
        +
Human review
```

The strongest protection is a credential that cannot send (but this is unusual to use). Incoming email should also be treated as untrusted input because it can contain prompt-injection instructions. **Hermes supports sender and channel restrictions for messaging integrations**.

---

## 10. Coding agent

```mermaid
flowchart TD
    H[Human] --> HD[Hermes Desktop]
    HD --> P[Coding profile]
    P --> VM[Linux VM or coding workspace]
    VM --> C[Coding agent]
    C --> F[Project files]
    C --> G[Git branch]
    C --> T[Tests and renders]
    G --> R[Human reviews diff]
    R --> M[Merge or export]
```

The coding agent may use:

- Zed;
- Claude Code;
- OpenCode;
- Hermes terminal tools;
- Git;
- project-specific creative software.

Recommended access:

```text
Read/write:
projects/media-art-project/

Read:
shared/project-context/

No access:
private/
email/
unrelated projects/
```

Use a Git branch or separate clone. Require review before merging, publishing, or overwriting final exports.

---

## 11. Climate-research agent

```mermaid
flowchart TD
    S[Websites, RSS feeds, APIs] --> R[Climate research agent]
    R --> D[Deduplicate]
    D --> X[Extract and summarise]
    X --> M[Record source and dates]
    M --> A[Research archive]
    A --> H[Human review]
    H --> V[Obsidian climate knowledge base]
    R --> L[Research log]
```

Suggested folders:

```text
research/climate/
├── raw/
├── sources/
├── entities/
├── concepts/
├── synthesis/
├── unresolved/
└── log.md
```

Record:

```yaml
title: Source title
source_url: https://example.org/article
published: 2026-11-20
retrieved: 2026-11-21
source_type: paper | government | journalism | advocacy | company
status: unreviewed
```

For continuous collection, use a dedicated VM or remote machine with:

- scheduled jobs;
- limited network access;
- storage limits;
- separate credentials;
- error logs;
- an append-only raw archive.

---

## 12. Matrix and Discord communication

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

## 13. File exchange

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

## 14. Manual installation and agent-assisted installation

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

## 15. What “do not expose Hermes to the public internet” means

This does **not** prevent Hermes from accessing websites.

It means:

- do not publish the Hermes connection URL;
- do not open a router port to Hermes;
- do not run an unauthenticated public dashboard;
- do not bind the Hermes server to every public network interface;
- do not expose SSH publicly without proper protection.

These are different:

```text
Outbound web access:
Hermes → websites and APIs
```

```text
Inbound public access:
Internet → Hermes backend
```

Outbound access may be required for research. Inbound public access should remain disabled unless deliberately configured.

---

## 16. Recommended progression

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