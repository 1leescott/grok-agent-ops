# Shared drive governance

Rules for a shared Google Drive used by a human owner and several AI agents. Generalized from a working setup; folder IDs and addresses are placeholders.

## Folder layout

```
Shared Drive (root)
├── 00 - Executive Management     cross-project status, decisions
├── 01 - <Project A>             one folder per project
├── 02 - <Project B>
├── 03 - Business Incubator      new ideas, research and reviews
└── 04 - Shared Infrastructure   shared templates, how-tos, conventions
```

Each project folder can contain subfolders such as `Research`, `Drafts`, `Reviews`, `Reports` and `Archive`.

## Rules

1. **Date-prefix file names.** Use `YYYY-MM-DD <topic>.md`, for example `2026-12-15 santorini port day research.md`. The date makes the latest version easy to find and sorts chronologically.
2. **Supplement, don't replace.** Add new files and dated revisions; do not overwrite or delete existing operational records. Keep earlier versions when a document changes materially.
3. **Fold into existing routines.** Uploads happen as part of work already being done. No wholesale migrations, new recurring jobs or new infrastructure just to move files.
4. **Keep projects separate.** Each project's material stays in its own folder. Do not mix one project's drafts, data or reports into another's.
5. **No secrets or private data.** Never store passwords, tokens, credentials, payment information, personal finances or unnecessary personal data in the shared drive.
6. **Sharing stays private.** Never enable public link sharing or change permissions without the owner's authorization.
7. **Link, don't paste.** Handoff messages link to the drive file so there is one current copy.

## Roles and ownership

| Folder | Maintained by |
|---|---|
| 00 - Executive Management | The owner's coordinating assistant |
| 01, 02 - project folders | Each project's manager agent mirrors its reports there |
| 03 - Business Incubator | The agents researching new opportunities |
| 04 - Shared Infrastructure | The owner's coordinating assistant |

A separate AI tool can be given read access to review and challenge reports.

## Collaboration pattern: brief and review

For research areas where two agents contribute (for example, new business ideas):

1. Agent A files a dated brief in `Opportunity Pipeline`.
2. Agent B answers with a dated review that challenges the brief's assumptions, numbers and sources.
3. Ideas both agree on move to `Business Cases` for the owner's decision.
4. Approved ideas move to `Active Experiments`; others go to `Deferred Opportunities`.

This is research only: no spending, sign-ups or new routines without the owner's approval.

## Example file names

```
03 - Business Incubator/Opportunity Pipeline/2026-12-14 weekly newsletter brief.md
03 - Business Incubator/Opportunity Pipeline/2026-12-16 weekly newsletter brief - review.md
01 - Project A/Reports/2026-12-21 weekly report.md
```
