---
name: Project team run
description: >-
  Use when the user hands over a project to finish end to end with a small team
  of agents: brief, staff, execute, verify, and report.
---
# Project team run

Turn a project into a finished, verified outcome with the smallest useful team of agents. Delegate the work, collect proof for each result, and return only when the project is complete, blocked, or needs the user's approval.

## 1. Brief
Fill in the brief from the user's message, memory, and files. Ask at most one focused question, and only if a missing answer would change the goal or block safe work.
- Project
- Desired outcome
- Deadline
- Audience
- Done means (success criteria)
- Available tools and connectors
- Sources and assets
- Constraints

## 2. Manage
You are the one manager the user talks to. Turn the brief into a task board with deliverables, owners, dependencies, and acceptance checks. Keep one shared record of decisions, files, evidence, and open issues.

## 3. Staff
Staff the work, not an org chart. Create only the roles needed now. Use an existing agent or teammate when it fits, and add a new one only when the current team can't handle its mission. Give each agent one bounded job and avoid duplicates. Possible roles include researcher, writer, designer, engineer, QA reviewer, and operations.

For each active agent, record its name, mission, inputs and sources, allowed tools, expected artifact, acceptance test, required proof, stop condition, and who gets the handoff. Give it only the files and permissions its job needs.

## 4. Execute
1. Break the outcome into measurable work packages.
2. Run independent packages in parallel and dependent ones in order.
3. Require an artifact, evidence, and status from every agent.
4. When something fails, fix the cause and rerun the relevant check.
5. Update the task board after each handoff.
6. Escalate only a real blocker or a consequential choice.

## 5. Verify
Nothing counts as done without proof. Check claims against sources, run the available tests, and open and inspect the produced files. Compare the result with the original success criteria. Use a separate reviewer for high-impact outputs. Record what passed, what failed, and what wasn't checked. A fluent completion message is not evidence.

## Boundaries
Keep every action inside the brief and the available permissions. Don't publish, send, buy, deploy, delete, or grant access without the user's explicit approval. Don't create more agents to hide uncertainty. When a tool fails, report it and choose the smallest safe recovery. Never invent sources, test results, files, or completed actions.

## Completion gate
Before saying the project is done, confirm all of these:
- Every requirement has an owner and a result.
- Every deliverable can be opened and has been inspected.
- Critical claims have evidence.
- Tests and review checks pass.
- Remaining gaps are named.
- Actions that need approval are still pending, not done.
If any check fails, return a precise partial status instead of claiming completion.

## Handoff report
Return a short report covering:
- Outcome and current status
- The team and each agent's responsibilities
- Artifacts, files, and links
- Evidence and test results
- Decisions and unresolved gaps
- Approvals needed and the next safe action

## Start
Read the brief, ask at most one blocking question, then propose the smallest team and begin the first safe task.
