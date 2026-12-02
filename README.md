# Singletrack skills

Singletrack runs intake, facilitation and the delivery rhythm for product teams that build with
AI agents. A product manager brings an idea. Singletrack turns it into requirements that agents
can finish, sorts it at a gate, aligns the team in one context burst, builds it with human stops,
and ends with a retro that improves the process.

More at [singletrack.work](https://singletrack.work).

## The flow

| Skill | Step | Output |
|---|---|---|
| [`singletrack-intake`](skills/singletrack-intake/SKILL.md) | Idea and clarification, with the PM intent coach | A confirmed intent |
| [`singletrack-gate`](skills/singletrack-gate/SKILL.md) | Gate 1 and the traffic light | BRD, epic, or a color and an owner |
| [`singletrack-burst`](skills/singletrack-burst/SKILL.md) | Context burst | The shared record that agents build against |
| [`singletrack-build`](skills/singletrack-build/SKILL.md) | Scout, spec, build, verify, with human stops | The work, and a verdict with evidence and a commit hash |
| [`singletrack-retro`](skills/singletrack-retro/SKILL.md) | Retro and process update | Approved edits to `AGENTS.md` or the process |

Every step writes to the request's record before it hands off.

## Three layers

Use the most capable layer that your tools support. All three run the same flow.

1. **Skills.** The five folders under `skills/`, in the open [Agent Skills](https://agentskills.io/)
   format: a folder with a `SKILL.md`. For AI agents that load skills.
2. **MCP server.** [`singletrack-mcp`](https://github.com/vlutton/singletrack-mcp) gives the
   same five steps as prompts, and three tools that keep the record and the intake queue. For
   any app that supports the Model Context Protocol.
3. **Starter prompt.** [`starter-prompt.md`](starter-prompt.md) runs the intake, the gate and
   the traffic light in any chat assistant. No install.

## Install the skills

With the open-source [`skills`](https://github.com/vercel-labs/skills) CLI, which finds the AI
agents on your computer and installs to each one:

```bash
npx skills add vlutton/singletrack-skill
```

Or by hand: copy a folder from `skills/` into your agent's skills folder. Each skill stands
alone.

## The starter prompt

Open [`starter-prompt.md`](starter-prompt.md). Copy everything below the line, and paste it into
any chat assistant. It keeps the record in the chat, as markdown blocks for the PM to save with
the ticket.

## The record

By default, the record is markdown in your repo:

```
.singletrack/<state>/<request-id>/<NNN>-<step>.md
```

- **States:** `intake`, `brd`, `epic`, `red`, `yellow`, `green`, `building`, `done`. Each state
  is a folder. A request's state is the folder that holds it. No file stores the state.
- **Request ID:** the date, a slug of the title, and four random hex characters, for example
  `2026-11-28-saved-carts-3f9a`.
- **Steps:** `intake`, `gate`, `burst`, `build`, `verify`, `retro`, `note`. Each step is one
  numbered file, starting at `001`.
- **Owner:** the step that sets a color names the person who drives next.

## Connect your tracker

Singletrack has no code for any tracker. Fill in [`tracker-prompt.md`](tracker-prompt.md) once
and save it as `.singletrack/tracker.md`. The skills then post each step to your tracker, with
the tracker tool your AI assistant has. The markdown record stays the source.

## Add-on: `haiku`

[`haiku`](skills/haiku/SKILL.md) is optional. It is for one vendor, and it is outside the
five-step flow. It hands one well-bounded implementation task to a small, cheap model, while the
larger model keeps the architecture and the review. Read more in the
[blog post](https://singletrack.work/blog/delegating-to-haiku-for-cost).

## License

[ISC](LICENSE)
