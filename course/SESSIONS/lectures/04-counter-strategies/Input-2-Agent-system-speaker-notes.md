# Speaker notes: Input 2. A small agent system

**One vault, different agents**

The note states the principle in those words: one vault can hold shared knowledge, and different agents should have different permissions, tools, schedules, and workspaces.

The three lines are the agents in the core architecture: an email agent with email tools and a mail workspace, a coding agent with project tools and a project workspace, and a research agent with web/search tools and a research workspace.

---

**Core architecture**

The slide is the note's core flowchart, copied whole. Read it from the human down. Each agent has its own tools and its own workspace. The three paths meet again only at the shared knowledge base, which the note names as Obsidian / Markdown.

Say the note's warning: do not give every agent access to the whole vault.

A workspace, in the note, is a file location and a space in the knowledge base or vault.

---

**Separate access**

The note lists five controls: separate workspaces, separate credentials, separate tool lists, separate write permissions, and human review before shared notes are changed.

The password line is the note's own example: email access should not have the same password as Git access.

---

**Complete architecture**

The slide is the note's complete architecture flowchart, copied whole. The note calls it the architecture for one local email client and two agents on one Linux VM.

The human uses Hermes Desktop and Obsidian. Obsidian opens the LLM Wiki. Hermes Desktop holds three profiles: email, coding, and research.

Email Profile leads to the Email Agent. That agent has an email workspace, an email API, an email exchange, and email credentials.

Coding Profile leads to the Coding Agent. That agent has a coding workspace, a Git repository, a coding exchange, and Git credentials.

Research Profile leads to the Research Agent. That agent has a research workspace, web and feeds, a research exchange, and research credentials.

Only the three exchange boxes send into the LLM Wiki. The whole workspace does not move there.

The coding profile and the research profile connect to a Linux VM. The VM holds the coding workspace and the research workspace. The diagram does not connect the email profile to that VM.

A Matrix or Discord bot can act as a remote interface to a Hermes profile. Restrict allowed users, allowed rooms or channels, available profiles, available tools, file access, and external actions. Do not expose a general-purpose agent to an open public channel. The note says Hermes supports Discord channel allowlists and Matrix integration.

Separate channels in the note are `#email-drafts`, `#coding-project`, and `#climate-research`.

A phone message should normally trigger a status request, a research query, a draft, a task proposal, or a report. It should not automatically trigger sending email, deleting files, publishing work, or changing credentials.

---

**Karpathy-style vault**

The slide is the note's vault tree, copied whole. The top of `CVC-Vault/` is `SCHEMA.md`, `index.md`, `log.md`, then `shared/`, `research/`, `projects/`, `email/`, and `private/`.

`shared/` holds `concepts/`, `references/`, `decisions/`, and `project-context/`.

`research/climate/` holds `raw/`, `sources/`, `entities/`, `concepts/`, `synthesis/`, and `index.md`. `inbox/` sits next to `climate/`, not inside it.

`projects/media-art-project/` holds `README.md`, `AGENTS.md`, `source/`, `code/`, `assets/`, `tests/`, `exports/`, and `notes/`.

`email/` holds `drafts/`, `summaries/`, `rules.md`, and `log.md`.

`private/` holds `journal/` and `personal/`.

---

**Two-layer design**

The slide is the note's two-layer diagram, copied whole. Each agent works in its own place. Only reviewed outputs move into the shared knowledge base. Obsidian is where a human reads, edits, and discusses that shared layer.

The note says again: the shared vault should not be the only workspace. Only selected results move into the shared vault.

---

**What this reduces**

The note says the two-layer design reduces accidental cross-task access, prompt injection spread, irrelevant context, conflicts between agents, and uncontrolled edits to artistic notes.

---

**Recommended ownership**

The slide is the note's ownership table, copied whole. Email, coding, and research do not get the same write rights. The human reviews `research/climate/`, approves or sends from `email/drafts/`, and owns changes to `SCHEMA.md`.

The note says the table is not a security boundary by itself. Enforce it with operating-system permissions, container mounts, separate accounts, and agent configuration.

---

**Hermes as the control layer**

The slide is the note's Hermes tree, copied whole. The note says Hermes can usually act as the general interface: an email skill, a coding handoff, a research skill, Obsidian or filesystem access, and optional MCP servers.

It also says Hermes should not automatically have all permissions.

---

**Hermes profiles**

The slide is the note's profile block, copied whole.

The note says several profiles can be used from the same Hermes Desktop app.

Email profile: email tools, email workspace, draft creation, no project files.

Coding profile: project folder, terminal, Git, tests, no email tools.

Research profile: browser or feeds, climate workspace, append-only archive, no email sending.

If the runtime does not support clean profiles, the note says to use separate operating-system users, containers, or separate Hermes data directories.

---

**Email agent**

The workflow in the note is: incoming mail, the agent reads metadata and the message, applies rules for sender, subject, labels, and urgency, moves or labels the mail, creates a summary, and creates a reply draft. A human reviews. A human sends.

The agent may read selected folders, classify messages, apply labels, move messages, create drafts, and write summaries to `email/summaries/`.

It should not initially send, delete, modify account settings, access personal folders, forward mail, open attachments automatically, or write to the shared project vault.

The rules example allows read of inbox, course, and project, and write of labels, `email/drafts`, and `email/summaries`. Send, delete, forward, archive, and opening an external attachment require approval. It never accesses private mail or changes account settings.

Treat incoming mail as untrusted input. An email can contain instructions intended to manipulate the agent.

The approval line in the note is: collect, classify, draft, review, approve, publish or send.

---

**Coding agent**

Hermes does research, project context, task preparation, notes, and the handoff. Zed, Claude Code, or Open Code do the repository editing, testing, and diff review. Obsidian holds the human-readable project memory and reflection. Git holds history, rollback, and review.

The agent gets read/write access to the project clone. It does not get the full personal vault, email tools, personal credentials, automatic publishing, or automatic deletion or overwrite of final exports.

Use a separate Git branch or clone. The note's order is: inspection, short plan, small edit, verification, diff review, human approval.

---

**Coding workspace**

The slide is the note's coding workspace tree, copied whole. It is `media-art-project/` with `AGENTS.md`, `src/`, `patches/`, `scripts/`, `assets/`, `tests/`, `renders/`, and `notes/`.

---

**Research agent**

The note's path is RSS feeds, websites, and APIs, then the research agent. It collects, deduplicates, records date and source, summarises, classifies, and flags uncertain claims. A human reviews. The result goes to the climate research archive.

Preserve source URL, publication date, retrieval date, author, source type, a quoted or extracted passage, a summary, confidence, contradictions, and possible relevance to the artwork. The note says confidence is usually a rather untrustful value, but it can be helpful if used with care. Relevance to the artwork means why the LLM chose this in the given context.

The record example uses `status: unreviewed`.

For 24/7 operation, the note says to use a scheduled job or a server, not an unrestricted agent on a personal workstation.

---

**Climate folder**

The slide is the note's climate archive tree, copied whole. The folders are `raw/`, `sources/`, `entities/`, `concepts/`, `synthesis/`, `unresolved/`, `index.md`, and `log.md`.

---

**Deployment: main PC**

The slide is the note's main-PC diagram, copied whole.

The note says this is suitable for reading notes, drafting, low-risk file organisation, local model inference, short, supervised tasks, and work in a disposable project directory.

Do not use this mode for unattended email, 24/7 web research, unknown repositories, unreviewed MCP servers, automatic sending or publishing, private vault access, or destructive commands.

The note says Hermes documentation describes the local backend as having no isolation. It relies on host-level permissions and approval checks, not a separate security boundary. The note marks the exact "no isolation" wording on the live Hermes page as not verified on 2 December 2026, beyond course notes that quote it.

On a main PC, the note also calls these usually acceptable: local Markdown notes, read-only repository inspection, local model inference, editing a disposable project, email drafts without sending, supervised web research, scripts with no network access, and agent work inside a separate Git clone.

Move the work to Docker, a VM, or another machine when the agent runs unattended, has network access, reads untrusted content, installs packages, controls email (also actively sending, or opening attachments), connects to live creative software, handles personal or confidential data, uses third-party skills or unknown MCP servers, writes to many files, or runs continuously.

---

**Deployment: Docker**

The slide is the note's Docker diagram, copied whole.

Suitable for coding in an untrusted repository, scheduled research, third-party tools, reproducible experiments, and agents that need network access but not the rest of the host.

Use a small writable workspace, read-only source mounts, no full home-directory mount, no full Obsidian-vault mount, explicit environment variables, network disabled unless required, non-root operation, resource limits, and persistent output only through a reviewed directory.

The note says the Hermes Docker backend applies hardened settings such as dropped capabilities, no-new-privileges, process limits, and a read-only root filesystem. Docker still does not provide perfect isolation.

---

**Deployment: virtual machine**

The slide is the note's virtual-machine diagram, copied whole.

Suitable for stronger separation from the main system, testing unfamiliar agents, a complete Linux environment, testing scheduled services, and keeping a research agent separate from personal files.

The tools named in the note are UTM, VMware, VirtualBox, Hyper-V, QEMU/KVM, and Proxmox on a separate machine.

A shared folder is a bridge back to the host. The note lists copy-in / copy-out, one-way export folders, disabled clipboard sharing, disabled drag-and-drop, snapshots before experiments, separate credentials, and no personal home-directory mount.

For a beginner setup, select NAT.

Install manually: VM software, the Linux image, the VM user account, the VM network mode, the SSH key, Hermes Desktop, Obsidian, email authorisation, API keys, GitHub or GitLab access, and shared-folder settings. The agent may assist with system packages, Git, Python or Node, Hermes, Zed or Claude Code, project dependencies, folder creation, configuration files, setup scripts, feed collectors, logs, and documentation. Review commands that install unknown software, change firewall or SSH settings, copy credentials, mount folders, expose ports, modify permissions, or schedule unattended jobs.

---

**Deployment: server or VPS**

The slide is the note's server diagram, copied whole.

Suitable for 24/7 research, scheduled feed collection, a gateway that must run while the laptop is off, and work that should not run on the personal workstation.

The note lists these risks: server compromise, exposed ports, provider access, forgotten credentials, backup leakage, and uncontrolled storage growth.

Use SSH keys, firewall rules, updates, restricted accounts, private networking, and minimal data.

---

**Recommended deployment**

The slide is the note's recommended-deployment table, copied whole.

Email stays on the main PC, supervised and draft-only, because a human must approve actions.

Coding stays on the main PC with a separate Git clone, or in Docker, for review and rollback.

Climate research uses Docker on a separate machine or a VPS, because it is scheduled and network-facing.

An experimental MCP uses Docker or a VM, because third-party tools can execute code.

Personal notes stay on the main PC, read-only to most agents, so artistic and private material stay under human control.

---

**Progression: basic**

The slide is the note's basic progression tree, copied whole. The main computer holds Hermes Desktop, Obsidian and the Karpathy LLM Wiki, and local agents.

---

**Progression: intermediate**

The slide is the note's intermediate progression tree, copied whole. Hermes Desktop and Obsidian stay on the main computer, and one Linux VM holds the coding profile and the research profile. Email remains local and draft-only.

---

**Progression: advanced**

The slide is the note's advanced progression tree, copied whole. The email profile goes to an email VM or a restricted local setup, the coding profile goes to a coding VM, and the research profile goes to a research VM.

The note's closing line for that progression: keep Hermes Desktop, Obsidian, and human review on the main computer. Give each profile only the credentials, tools, files, and write permissions required for its task. Run higher-risk or unattended work in Docker, a VM, or a separate machine.

---

**Local backend**

The slide is the note's local-backend diagram, copied whole. The Hermes Desktop app is the user-facing interface. This can stay local. The Hermes backend is the running service that coordinates conversations, model requests, memory, skills, tools, terminal execution, scheduled jobs, MCP connections, and profiles. In this diagram the backend is on the main computer.

---

**VM backend**

The slide is the note's VM-backend diagram, copied whole. Hermes Desktop stays on the main computer. SSH reaches the Hermes backend inside the Linux VM.

Hermes can use local, Docker, or SSH execution backends. The SSH backend runs commands on a remote machine or VM.

---

**Profile backends**

The slide is the note's profile-backend block, copied whole. Email can point to a local backend or an email VM. Coding points to a coding VM. Research points to a research VM.

---

**SSH**

The slide is the note's SSH line, copied whole. SSH means Secure Shell. It is an encrypted connection for logging into another computer and running commands there.

SSH can provide remote terminal access, encrypted communication, authentication with passwords or keys, file transfer, and port forwarding. A profile can name the host, the user, and a key. Use SSH keys where possible. The private key stays on the main computer. The public key is installed in the VM.

---

**NAT**

The slide is the note's NAT flowchart, copied whole. NAT means Network Address Translation. In a basic VM setup, it lets the VM use the main computer's internet connection.

The VM can access websites and model providers, and it can download updates. Websites normally cannot initiate a connection directly into the VM. The VM does not normally appear as a separate public computer. NAT does not prevent the VM from sending data out. An agent with internet access can still upload data.

For a beginner setup, select NAT. An agent can help test the network and configure SSH after the VM exists. Do not let an agent automatically open router ports or expose services publicly.

---

**Git exchange**

The slide is the note's Git exchange diagram, copied whole. The note says Git is best for coding. The same repository is on the main computer and in the coding VM.

---

**SFTP or SCP**

The slide is the note's SFTP or SCP diagram, copied whole. The note says this is best for selected files, between the main computer and the research VM.

---

**Exchange folders**

The slide is the note's exchange-folder tree, copied whole. The folders are `to-coding/`, `from-coding/`, `to-research/`, `from-research/`, and `from-email/`.

Avoid mounting the entire home directory or Obsidian vault into every VM. Use small, explicit exchange folders.

---

**Tailscale**

Tailscale is the private network. It is a virtual network over the public internet. [WireGuard](https://www.wireguard.com/) is the encrypted tunnel under it. Each machine gets a stable private address. The laptop can change place. No router port is opened. A second [WireGuard](https://www.wireguard.com/) mesh is not needed.

---

**Hermes remote and RustDesk**

Hermes remote drives the agent and does not draw the vvvv or Gamma window. RustDesk shows that window, only over the Tailscale address, with rendezvous and relay off.

HTTP on the tailnet is acceptable only while the listener stays on Tailscale and has a password. A node on the tailnet can still read HTTP. Do not publish the port outside Tailscale.

The path on the slide is `research/software&DataManagement/Structure Example for a shared knowledge base with several specialised agents.md`.
