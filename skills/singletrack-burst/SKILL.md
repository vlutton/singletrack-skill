---
name: singletrack-burst
description: Align the PM and the builders on requirements, approach and dependencies in one pass, before work starts. Use on Yellow and Green requests.
---

# Context burst

One consolidated pass on context and intent. The PM and the builders agree on requirements,
approach and dependencies before work starts. This pass replaces the scattered threads of
clarification.

## When to use

- The gate passed the request as Yellow or Green.

## What you need

- The confirmed intent and the gate result.
- The engineer who drives next, and the PM.
- Access to the codebase, if the work is software.

## Steps

1. **On Yellow, the engineer drives.** Go through each requirement with the engineer. Make each
   one clear enough to build. Agree on the approach. Bring the PM in for each change to a
   requirement.
2. **On Green, keep it short.** Confirm that the requirements and the approach are still right,
   and go on.
3. Find the dependencies: other teams, other services, data, approvals, and other requests in
   progress that touch the same parts of the system.
4. Name the risks, and what the team does if each one happens.
5. Write the shared record. It is the one record that the agents build against:
   - **Requirements:** the confirmed list, with edge cases.
   - **Approach:** how the team builds it, in a few sentences.
   - **Dependencies:** each one, and who owns it.
   - **Risks:** each one, and the response.
   - **Success criteria:** the final list.
   - **Confirmed by:** for each section, the person who confirmed it.
6. **Ask for a go.** A person says "go" before work starts. Without a go, record the step but do
   not hand off.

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

For this step: the step name is `burst`. The body is the shared record, and the name of the
person who said go. Do not move the request.

## Hand-off

Next: build (`singletrack-build`).
