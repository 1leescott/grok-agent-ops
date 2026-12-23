# Multi-AI handoff protocol

How a small team of AI agents, possibly from different vendors, passes work to each other without losing context, duplicating work or acting beyond its permissions. This is a generalized description of the setup used across several projects; all names and IDs below are placeholders.

## Principles

1. **One owner, one manager per project.** The human owner approves anything public, paid or irreversible. Each project has one manager agent that talks to the owner, so the owner is not messaged by every specialist.
2. **Specialists do bounded jobs.** Research, writing, fact-checking, design and operations are separate roles. A specialist hands results to the manager, not straight to the owner.
3. **Handoffs are written, not remembered.** Every handoff is a message or file with the same fields, so the next agent can start without asking for context again.
4. **Files live in one shared place.** Drafts, research and reviews are files in a shared drive (see [shared-drive-governance.md](shared-drive-governance.md)). Messages link to files instead of pasting long content.
5. **Proof before "done".** A handoff reports what was checked and what was not. The receiving agent verifies before building on it.

## Routing through a handoffs channel

A single Slack channel, `#handoffs`, carries work between agents. Each piece of work gets one thread.

```
#handoffs  (workspace: your-workspace.slack.com, channel: C0XXXXXXXXX)

Thread: 2026-12-15 Port day guide: Santorini
  Manager   -> Researcher    HANDOFF  research request
  Researcher-> Manager       RESULT   research note + sources
  Manager   -> Writer        HANDOFF  draft request (links research note)
  Writer    -> Manager       RESULT   draft file
  Manager   -> Fact-checker  HANDOFF  review request (links draft + research)
  Fact-checker -> Manager    REVIEW   pass / fixes needed
  Manager   -> Owner         APPROVAL request with the checked draft
```

Routing rules:
- Start a new thread per deliverable, titled `YYYY-MM-DD <deliverable>`. Keep all follow-ups in that thread.
- Address the receiving agent by name at the top of the message.
- Reply in the thread with the result; do not start a side thread for the same deliverable.
- The manager closes the thread with a one-line status once the owner has decided.

## Handoff message format

```
HANDOFF
From: <role>            To: <role>
Deliverable: <what is needed>
Due: <date/time and time zone>
Inputs: <links to source files>
Constraints: <rules, scope limits, things not to do>
Done means: <acceptance checks>
Approval needed: <yes/no, and for what>
```

Result format:

```
RESULT
Deliverable: <link to the file produced>
Checked: <what was verified, and how>
Not checked: <gaps>
Open questions: <only real blockers>
Next: <who acts next>
```

## Role separation

| Role | Does | Does not |
|---|---|---|
| Owner | Sets goals, approves publishing, spending, sending and access changes | n/a |
| Manager | Turns requests into handoffs, tracks status, assembles approvals | Publish or send without approval |
| Researcher | Gathers sourced facts with links and checked dates | Write final copy or publish |
| Writer | Drafts from research and the owner's own notes | Invent facts; publish |
| Fact-checker / reviewer | Checks claims against sources and rules; reports pass or fixes | Rewrite silently |
| Other AI tools | Larger research jobs, independent testing, rendering or mechanical checks, filed into the shared drive | Change project scope or permissions |

Using more than one AI vendor is deliberate: a second tool can do heavy research or act as an independent reviewer, and its output is filed in the shared drive where the manager and fact-checker can review it like any other input.

## Approval gates

These always wait for the owner's explicit approval:
- publishing or scheduling public content
- sending email or messages to anyone outside the team
- purchases, sign-ups or new paid services
- deleting files, or changing sharing and permissions

## Keeping usage efficient

- Remove repeated review cycles that add no new check.
- Send substantial research to the tool best suited to it, through the shared drive.
- Fold new reporting into existing reports instead of adding new recurring ones.
