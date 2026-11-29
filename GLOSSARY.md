# Skills

## Usage

- Use only the terms below for these concepts, in output and in files.
- Read an _Avoid_ word from the user as its term. Answer with the term.
- Never introduce a synonym. If a new concept needs a name, add it here.

## Language

### Skills

**User**:
Whoever runs a **Skill** and makes its **Decisions**: a person or an agent.
_Avoid_: Human, person

**Skill**:
One folder in a **Category** whose `SKILL.md` tells an agent how to do a task.
_Avoid_: Command, prompt, plugin

**Category**:
A folder in `skills/` grouping related **Skills**: `engineering`,
`productivity`.
_Avoid_: Bucket, group

**Upstream**:
The mattpocock/skills repo this skill set was seeded from.
_Avoid_: Origin, source, parent

**Copied Skill**:
A **Skill** whose body and **References** match its **Upstream** Skill.
_Avoid_: Original, vendored skill

**Adapted Skill**:
A **Skill** whose body or **References** differ from its **Upstream**
Skill.
_Avoid_: Modified, forked skill

**Reference**:
Any file a **Skill**'s `SKILL.md` links to, read only when needed.
_Avoid_: Appendix, attachment

### Grilling

**Shared understanding**:
The state where the agent and the user agree on every **Decision** of a
topic, with nothing silently assumed.
_Avoid_: Alignment, consensus

**Design tree**:
A topic modeled as decisions, where each answer opens follow-up decisions.
_Avoid_: Decision tree, question list

**Round**:
Every question the answers so far make answerable, asked in a single turn.
_Avoid_: Level, batch

**Recommendation**:
The answer the agent proposes for a question, accepted by a plain _yes_.
_Avoid_: Default, suggestion

**Fact**:
An answer the agent can look up itself, so it never asks the user for it.
_Avoid_: Info, detail

**Decision**:
A choice only the user can make, so the agent asks and waits.
_Avoid_: Preference, call

**Sub-agent**:
An agent started with a fresh context to look up **Facts** in parallel.
_Avoid_: Subagent, helper, worker

### Records

**ADR**:
One file recording one decision and why the alternatives lost.
_Avoid_: Decision log entry, design doc

**ADR id**:
The `<YYYYMMDD-HHMM>-<short-kebab-title>` name of an **ADR** file.
_Avoid_: Number, slug

**Accepted ADR**:
An **ADR** merged into `main`; only its `status` line may change later.
_Avoid_: Approved, final

**Superseded ADR**:
An **Accepted ADR** replaced by a newer **ADR**, marked
`status: superseded by <ADR id>`.
_Avoid_: Overridden, replaced

**Deprecated ADR**:
An **Accepted ADR** that no longer applies and has no replacement.
_Avoid_: Obsolete, retired

**Related ADR**:
An **ADR** listed by **ADR id** in another **ADR**'s `related:` list.
_Avoid_: Linked, connected
