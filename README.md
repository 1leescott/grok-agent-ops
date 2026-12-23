# grok-agent-ops

Reusable agent skills and operating patterns for running a small team of AI agents on real work: clear roles, written handoffs, a governed shared drive, and checks that require proof before anything counts as done.

Built while running several content and product projects with Grok Bot agents alongside other AI tools used for research and independent review.

## Skills

Each skill is a `SKILL.md` with a name, a description of when to use it, and the instructions themselves. Copy a folder into your agent's skills directory.

| Skill | What it does |
|---|---|
| [`skills/anti-slop-design`](skills/anti-slop-design/SKILL.md) | Design and review pages, decks, graphics and short videos so they look deliberately made rather than AI-generated: a "no" list of default fonts, gradients, card layouts and stock phrases, plus a render-and-check routine. |
| [`skills/email-standards`](skills/email-standards/SKILL.md) | A six-step routine for drafting email for an owner (intent, context, tone, accuracy, clarity, final check), with a learning rule for the owner's corrections. It never grants permission to send. |
| [`skills/project-team-run`](skills/project-team-run/SKILL.md) | Run a project end to end with the smallest useful team of agents: brief, manage, staff, execute, verify, and a completion gate with a handoff report. |

The skills are lightly generalized for reuse: references to a specific owner or account are replaced with "the owner".

## Operating patterns

| Doc | What it covers |
|---|---|
| [`docs/multi-ai-handoff-protocol.md`](docs/multi-ai-handoff-protocol.md) | Routing work between agents through a Slack `#handoffs` channel with one thread per deliverable, standard handoff and result message formats, role separation, approval gates, and using more than one AI vendor for research and independent review. |
| [`docs/shared-drive-governance.md`](docs/shared-drive-governance.md) | A shared drive layout, dated file names, supplement-don't-replace, project separation, no secrets, private sharing, and a brief-and-review pattern between agents. |

All workspace, channel and folder identifiers in the docs are placeholders.

## How it fits together

```
Owner ──► Manager agent ──► #handoffs thread ──► Specialist agents
                               │                      │
                               └──── links to ────────┘
                                      ▼
                          Shared drive (dated files)
                                      │
                     Reviewer / fact-checker ──► Manager ──► Owner approval
```

## Related repos

- [worked-example-ops](https://github.com/1leescott/worked-example-ops): build and QA tooling for AI prompt packs
- [practical-voyager-editorial](https://github.com/1leescott/practical-voyager-editorial): the editorial playbook for The Practical Voyager

## License

MIT. See [LICENSE](LICENSE).
