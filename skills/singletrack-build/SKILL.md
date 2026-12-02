---
name: singletrack-build
description: Build a request from its shared record, in four phases with human stops: scout, spec, build, verify. Use after the context burst has a go.
---

# Build

Agents build against the shared record from the context burst. The work goes through four
phases. A person decides at each stop. Do not skip a phase, and do not go past a stop without a
person's go.

## When to use

- The context burst for this request has a go.

## What you need

- The shared record from the context burst.
- Write access to the workspace.

## Steps

1. **Scout.** Read the parts of the system that the work touches. Look for hidden dependencies,
   code that already does part of the job, and patterns to follow. Propose two or three
   strategies, each with its tradeoffs. Say which one you recommend, and why.
   **Stop.** A person picks the strategy.
2. **Architect.** Write an exact spec for the chosen strategy: the files, the interfaces, the
   data, and the errors. Leave no design decision for the build. Show where the builder is
   likely to get stuck, and solve it in the spec.
   **Stop.** A person gives a go.
3. **Coder.** Do what the spec says, one phase at a time. Do not add patterns or features that
   the spec does not ask for. Run the checks at the end of each phase. If a check fails, fix it
   or go back to the spec. Do not hide a failure.
4. **Verifier.** Check the work against each success criterion, as an adversary would. Try to
   break it with edge cases.

Rules for every phase:

- **Quote what you cite.** "A reference names its source **and quotes the sentence it depends
  on**." A bare path makes the reader do the work later.
- **Criteria are commands.** "At least one criterion must be settleable by a named command." A
  criterion that needs a judgment is not a criterion. Rewrite it as a command, or delete it.
- **A verdict has three parts.** "A **PASS/FAIL verdict**, the **evidence** that settles it …
  and the **commit hash** the claim refers to." Without the hash, "done" is a claim that nobody
  can check.
- **Cite by identifier, not by path.** "`INT-G21` survives a file move; `intents/INT-G21.md`
  does not."
- **Status is position.** "Where an intent lives *is* its status." Do not add a status field,
  and do not keep a list of what is done by hand.

## The record

Every step writes to the request's record before it hands off.

1. If the `record_step` tool is available, call it with this step's output.
2. Else, if the workspace has a `.singletrack/` folder and you can write files, add this step's
   file yourself. Use the layout in the Singletrack README: one folder per request, under the
   folder for its state, and one numbered file per step.
3. Else, print this step's output as one markdown block. Head it
   `Record — <step> — <request ID>`. Ask the person to save it with the ticket.

If `.singletrack/tracker.md` exists, or the person gave you a tracker connection prompt, also
post the step to the team's tracker by its rules, with the tracker tool you have. If you have
no tracker tool, say so and go on.

If you cannot do 1, 2 or 3, stop and say why. Do not hand off a step that is not in the record.

For this step: when the Coder phase starts, record step `build`, with the chosen strategy and
the spec, and move the request to `building`. After the Verifier, record step `verify`, with
the verdict, the evidence and the commit hash. On PASS, move the request to `done`. On FAIL, do
not move it.

## Hand-off

- PASS: next, run the retro (`singletrack-retro`).
- FAIL: go back to the Scout or the Architect phase, with the evidence.
