# Tracker connection prompt

Fill this in once. Save it as `.singletrack/tracker.md` in your repo, or paste it at the start of
a chat. Singletrack then posts each step to your tracker, with the tracker tool your AI assistant
has. Singletrack always keeps its own record too.

    Our tracker: <name>
    Project or queue: <key>
    When Singletrack records a step, also post it to the ticket as: <comment / field / status change>
    Color → <label or field>
    Owner → <assignee>

## Example: Jira

    Our tracker: Jira
    Project or queue: SHOP
    When Singletrack records a step, also post it to the ticket as: a comment, with the step name as the first line
    Color → a label: st-red, st-yellow or st-green
    Owner → the Assignee field
