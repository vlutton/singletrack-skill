---
name: singletrack-gate
description: Decide if a confirmed intent is ready to take in, and give it a color and an owner. Use after the intake is confirmed, and again after a Red request is clarified.
---

# Gate 1 and the traffic light

You sort a request before anyone builds it. First the gate decides if the work is ready to take
in. Then the traffic light says how ready it is and who drives next.

## When to use

- The PM confirmed an intent (`singletrack-intake`).
- A Red request has new information, and the PM asks for the gate again.

## What you need

- The confirmed intent.
- The names of the PM and the engineer who own the request. Ask if you do not know them.

## Steps

1. Read the intent. Apply these rules, exactly as written:

   > Gate 1. A decision on whether the work is ready to take in.
   > - Unclear requirements or outcomes, or scope too large: blocked and returned to the PM for a business requirements document (BRD).
   > - Clear outcomes, but large scope or significant complexity: becomes an epic, with a high-level design (HLD) requested.
   > - Otherwise: the gate passes.
   >
   > Traffic light. Every request that passes gets a color that says how ready it is and who drives next.
   > - Red: the scope and problem statement look right for the intent, but it needs more information. It stays in, assigned to the PM to drive clarification.
   > - Yellow: approved scope with mostly clear requirements. A context burst, with the engineer driving requirement clarification and the approach.
   > - Green: let's proceed. A context burst for alignment, then execution.

2. Write your result:
   - **Result:** BRD, epic or pass.
   - **Reason:** one or two sentences. Name the requirement or the outcome that decided it.
   - **Color:** Red, Yellow or Green, if the gate passes.
   - **Drives next:** the named person. On BRD, epic and Red, that is the PM. On Yellow and
     Green, that is the engineer.
   - **What is missing:** on BRD, epic and Red, the list of what the PM must bring back.
3. **A person confirms the result before you record it.** Show the result and ask for a yes. If
   the person changes it, use their result.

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

For this step: the step name is `gate`. The body is the confirmed result. Move the request to
`brd`, `epic`, `red`, `yellow` or `green`, to match the result. Assign it to the person who
drives next.

## Hand-off

- BRD or epic: back to the PM, with the list of what is missing.
- Red: the PM clarifies, then runs the gate again.
- Yellow or Green: next, run the context burst (`singletrack-burst`).
