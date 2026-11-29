# Skills

A standalone agent skill set for engineering and productivity, seeded from
[mattpocock/skills](https://github.com/mattpocock/skills).

## Principles

- **Minimalism**: the fewest words and files that do the job; every line in a
  Skill earns its place.
- **Performance**: a small context footprint; References load only when
  needed, and Sub-agents look up Facts.
- **Reliability**: the same request gives the same behaviour, because Skills
  use the [glossary](./GLOSSARY.md)'s terms and never synonyms.

## Installation

Claude Code only, for now:

```
/plugin marketplace add drmendel/skills
/plugin install drmendel-skills@drmendel
```

Then run `/setup-drmendel-skills` once per repo before the engineering Skills.

## Skills

Only the Skills you invoke yourself are listed. The rest are picked up by the
agent when they fit.

### Engineering

- [grill-with-docs](./skills/engineering/grill-with-docs/SKILL.md): interview
  to sharpen a plan, recording the glossary and ADRs as you go
- [improve-codebase-architecture](./skills/engineering/improve-codebase-architecture/SKILL.md):
  find deepening opportunities and grill through the one you pick
- [implement](./skills/engineering/implement/SKILL.md): implement work from a
  spec or tickets
- [implement-spec](./skills/engineering/implement-spec/SKILL.md): implement the
  result of `/to-spec` and `/to-tickets`
- [now-what](./skills/engineering/now-what/SKILL.md): ask which Skill or flow
  fits your situation
- [retro](./skills/engineering/retro/SKILL.md): run a retrospective on a coding
  session
- [setup-drmendel-skills](./skills/engineering/setup-drmendel-skills/SKILL.md):
  configure a repo's issue tracker, triage labels and doc layout
- [to-spec](./skills/engineering/to-spec/SKILL.md): turn the conversation into
  a spec on the issue tracker
- [to-tickets](./skills/engineering/to-tickets/SKILL.md): break a plan into
  tracer-bullet tickets with blocking edges
- [triage](./skills/engineering/triage/SKILL.md): move issues and PRs through
  triage roles into agent-ready briefs
- [wayfinder](./skills/engineering/wayfinder/SKILL.md): plan work too big for
  one session as a map of decision tickets

### Productivity

- [grill-me](./skills/productivity/grill-me/SKILL.md): interview to sharpen a
  plan or design
- [handoff](./skills/productivity/handoff/SKILL.md): compact the conversation
  into a handoff for another agent
- [teach](./skills/productivity/teach/SKILL.md): learn a new skill or concept
  within this workspace
- [to-questionnaire](./skills/productivity/to-questionnaire/SKILL.md): turn an
  open decision into a questionnaire for someone else
- [wait-what](./skills/productivity/wait-what/SKILL.md): re-pitch a message
  that did not land

## Credits

Most Skills come from [mattpocock/skills](https://github.com/mattpocock/skills)
under the MIT license. See [NOTICE.md](./NOTICE.md) for which ones are copied
and which are adapted.

## License

[MIT](./LICENSE.md)
