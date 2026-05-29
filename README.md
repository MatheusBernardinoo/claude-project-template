# Estrutura Base Claude

This repository is the canonical starter template for every Claude Code project at Nexforce. It implements the **CLAUDE Technical Project Protocol V1.9**, which defines the minimum required structure, agent identity, session behavior, and pre-installed skills for any AI-assisted project in the Nexforce context.

Use this template as the foundation for new projects. Copy the directory, fill in the placeholders in `CLAUDE.md`, and start working.

---

## Directory Structure

```
/
├── CLAUDE.md                        Agent identity and session protocol
├── MEMORY.md                        Append-only log of decisions and context
├── FEEDBACK.md                      Append-only log of corrections and preferences
├── README.md                        This file. Navigation and documentation.
├── .gitignore                       Standard ignore rules for Claude Code projects
│
├── .claude/
│   └── settings.json                Claude Code permissions, env vars, and hooks
│
├── inputs/                          Raw input files for the agent to process
├── outputs/                         Files produced by the agent or workflow
├── references/                      Static reference documents (specs, docs, reports)
│
├── templates/
│   └── example-template.md          Starter template with OPMAX structure
│
├── skills/
│   ├── token-budget/
│   │   └── SKILL.md                 Reports token usage and context headroom
│   ├── compress-session/
│   │   └── SKILL.md                 Compresses history and logs decisions before overflow
│   ├── capture-feedback/
│   │   └── SKILL.md                 Persists corrections and validations to FEEDBACK.md
│   └── skill-suggester/
│       └── SKILL.md                 Recommends relevant skills for the current task
│
└── subagents/
    └── example-research-agent.md    Reference subagent definition for research tasks
```

---

## Root Files

### CLAUDE.md
The agent identity file. It defines:
- Project name, owner, and Nexforce unit
- Agent behavior rules that apply to every response (tone, formatting, positioning)
- The Session Protocol: what to read at start, what to log during, what to compress at the end
- A reference table of the 4 pre-installed skills

**When using this template:** Fill in the `[PLACEHOLDER]` fields in the YAML frontmatter and in the Project section. Add any project-specific instructions at the bottom.

### MEMORY.md
An append-only log for decisions, context, and blockers. The agent reads the last 3-5 entries at the start of every session to resume with full context.

**Rules:** Never edit or delete entries. Always add new entries at the top. Use the `[YYYY-MM-DD] [CATEGORY] Title` format.

**Categories:** DECISION, CONTEXT, BLOCKER, RESOLVED.

### FEEDBACK.md
An append-only log for corrections and validated preferences. The agent reads the last 5-10 entries at the start of every session. Captures both what to stop (corrections) and what to keep doing (validations).

**Rules:** Never edit or delete entries. Add at the top. Invoke the `capture-feedback` skill immediately when any correction or preference occurs, rather than waiting until the end.

### README.md
Navigation document. Update it as the project evolves to reflect new directories, integrations, or workflows added beyond the base template.

---

## Folder Roles

### inputs/
Place raw files the agent needs to process here: CSVs, JSON exports, screenshots, documents, or any data the workflow consumes. Not tracked by git by default; add files intentionally if they should be versioned.

### outputs/
Files produced by agent tasks land here: reports, generated code, analysis results, exports. Excluded from git in `.gitignore` by default. Add specific outputs to version control when they should persist as artifacts.

### references/
Static reference material the agent may read but does not modify: API documentation, product specs, architecture diagrams, regulatory guidelines, partner agreements. Commit these when the project benefits from versioned reference material.

### templates/
Document and prompt templates the agent uses to produce structured outputs. Each template file includes YAML frontmatter (`name`, `purpose`, `version`) and a body with `[PLACEHOLDER]` syntax for variable parts. The `example-template.md` file uses the OPMAX structure (Objective, Plan, Metrics, Actions) and serves as the canonical starting point for new templates.

### skills/
Each subdirectory is one skill. Every skill has a `SKILL.md` with YAML frontmatter (`name`, `description`, `version`) and a body that defines purpose, trigger conditions, instructions, and output format.

The 4 pre-installed skills (see below) are present in every project. Add new skills as the project grows.

**Note on `.claude/` vs. `skills/`:** The `skills/` folder is the protocol-canonical location for skill definitions in this template. If you want skills discoverable by the native Claude Code harness without invocation by name, you can also place them in `.claude/skills/`. The two locations serve different audiences: `skills/` is for documentation and portability, `.claude/skills/` is for harness-level auto-discovery.

### subagents/
Agent definitions for specialized tasks. Each file is a Markdown document with YAML frontmatter (`name`, `description`, `model`, `tools`) followed by instructions. Copy and customize `example-research-agent.md` to create agents tailored to this project.

---

## Pre-installed Skills

These four skills are required by the CLAUDE Technical Project Protocol V1.9 and must be present in every project.

### token-budget
Reports token usage and remaining context headroom. Assigns a GREEN / YELLOW / RED status and recommends whether to continue, compress, or start a new session. Invoke at the start of long sessions or before large tasks.

### compress-session
Summarizes what was accomplished, lists open items, logs decisions to `MEMORY.md`, and hands off cleanly before context overflow. Invoke when `token-budget` is RED or before ending a session with unresolved work.

### capture-feedback
Appends corrections or validated preferences to `FEEDBACK.md` immediately when they occur. Invoke as soon as the user corrects behavior or confirms a non-obvious approach. Capturing validations is as important as capturing corrections.

### skill-suggester
Analyzes the current task and recommends which available skills apply. Invoke at the start of complex or multi-phase sessions, or when the task scope is unclear.

---

## Using This Template for a New Project

1. Copy this directory to the new project location
2. Open `CLAUDE.md` and fill in every `[PLACEHOLDER]` field:
   - `name`, `description`, `version`, `owner`, `unit`
   - Project purpose and any project-specific instructions
3. Clear the log entries in `MEMORY.md` and `FEEDBACK.md`, keeping the headers and format guide. Add an initialization entry for the new project.
4. Update `README.md` to reflect the new project name and any structural changes
5. Configure `.claude/settings.json` with the permissions and environment variables this project needs
6. Add reference documents to `references/`
7. Add or customize templates in `templates/`
8. Add or customize subagents in `subagents/` if the project uses specialized agents

---

## Development Workflow

### Session start
1. Read the last 3-5 entries in `MEMORY.md`
2. Read the last 5-10 entries in `FEEDBACK.md`
3. If the session is likely to be long or multi-phase, invoke `skill-suggester` to orient the work

### During the session
- Drop input files into `inputs/` before asking the agent to process them
- Agent-produced files land in `outputs/` by default
- When the user corrects behavior: invoke `capture-feedback` immediately
- When a significant decision is made: log it to `MEMORY.md`
- For long sessions: invoke `token-budget` periodically; invoke `compress-session` if status hits RED

### Session end
- Run `compress-session` if there are unresolved items or the session was long
- Commit any `references/` files or `templates/` that should persist
- Do not commit `outputs/` unless the artifact is an intentional deliverable

### OPMAX alignment
Each task or workflow in this project should map to an OPMAX structure:
- **Objective:** what outcome is expected
- **Plan:** the steps to achieve it
- **Metrics:** how success is measured
- **Actions:** concrete tasks with owners and dates

The `templates/example-template.md` provides an OPMAX-structured document template.

---

## Configuration

### .claude/settings.json
Permissions, environment variables, and hooks for the Claude Code harness. Customize this file to:
- `allow`: add tool patterns that should not require confirmation (e.g., `Bash(git status:*)`)
- `deny`: block tool patterns that should never run
- `env`: set environment variables available to the agent
- `hooks`: define shell commands that run on agent events

`.claude/settings.local.json` is excluded from git and is safe for machine-specific settings.

---

## Nexforce Context

This template is designed for projects inside the Nexforce ecosystem. The three business units are:

- **Nexforce Marketplace:** software distribution, AI router, integration with Cloud Marketplaces
- **Nexforce Services:** software consulting and implementation
- **Nexforce Agents:** AI agent development and implementation

All agent outputs in Nexforce projects follow the company writing rules embedded in `CLAUDE.md`. The management methodology is OPMAX (Objective, Plan, Metrics, Action).

---

## Protocol Version

This template implements **CLAUDE Technical Project Protocol V1.9**.
When a new protocol version is released, update `CLAUDE.md` (the `protocol:` frontmatter field) and this README, then review the changelog for any new required files or skills.
