---
name: singletrack-retro
description: Look back on a delivered request and turn what the team learned into proposed edits to the agent instructions or the process. Use after a request is done.
---

# Retro and process update

The team looks back at what worked and what did not. Then each lesson becomes a proposed edit,
so that the next request goes better. A lesson that does not become an edit is lost.

## When to use

- A request passed the Verifier and is done.

## What you need

- The full record of the request.
- The people who worked on it, or their notes.

## Steps

1. Read the full record, from the intake to the verdict.
2. Ask the team, and note:
   - **What worked.**
   - **What did not work.** Look for clarification loops, rework, surprises in the scout, and
     criteria that were hard to check.
   - **What to change.**
3. Turn each change into a proposed edit, shown as a diff, to one of these:
   - **The agent instructions** in the codebase: `AGENTS.md` at the repo root. If there is no
     `AGENTS.md` but there is another agent instructions file, propose the edit to that file.
     If there is none, propose a new `AGENTS.md`.
   - **The team's copy of the Singletrack process.**
4. **A person approves each edit.** Show the edits one at a time. Apply only the approved
   edits.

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

For this step: the step name is `retro`. The body is the findings, and the list of edits that
were approved and rejected. Do not move the request.

## Hand-off

Done.
