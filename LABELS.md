# Public Label Taxonomy

Every issue in this repository uses a small, predictable set of labels so captains can filter by progress or feature area at a glance. The machine-readable definitions live in [`.github/labels.yml`](./.github/labels.yml).

## Status labels (mutually exclusive)

Every issue carries **one** `status:*` label at a time:

| Label | Color | Meaning |
| --- | --- | --- |
| `status:triage` | `#d4c5f9` | Newly reported; awaiting review, reproduction, or clarification. |
| `status:planned` | `#0e8a16` | Confirmed and scheduled for a future release. |
| `status:in-progress` | `#1d76db` | Actively being implemented or verified. |
| `status:shipped` | `#2ea44f` | Deployed and live on [roster.tennis](https://roster.tennis). |
| `status:not-planned` | `#cfd3d7` | Reviewed and closed without changes (with an explanation). |

Typical lifecycle:

```text
status:triage  →  status:planned  →  status:in-progress  →  status:shipped
                                 ↘
                                   status:not-planned
```

## Area labels

Area labels identify which part of Tennis Roster an issue relates to (one or more may apply):

| Label | Color | Covers |
| --- | --- | --- |
| `area:import` | `#fbca04` | Fixture, roster, CSV, PDF, or image imports. |
| `area:schedule` | `#5319e7` | Rounds, availability, lineups, fill-ins, and snack rosters. |
| `area:results` | `#006b75` | Match scores, washouts, player statistics, and ladders. |
| `area:mobile` | `#f9d0c4` | Mobile layouts, touch targets, dark mode, and accessibility. |
| `area:account` | `#c2e0c6` | Account sign-in, workspaces, cloud sync, and public share links. |

## Type labels

| Label | Color | Covers |
| --- | --- | --- |
| `bug` | `#d73a4a` | Something is not working as expected. |
| `enhancement` | `#a2eeef` | New feature or workflow improvement. |

## Applying labels to a fresh repository

Maintainers can create or update all labels with the GitHub CLI (`gh`):

```bash
gh label create "status:triage" --color d4c5f9 --description "Newly reported and waiting for review or reproduction." --force
gh label create "status:planned" --color 0e8a16 --description "Accepted and queued for an upcoming release." --force
gh label create "status:in-progress" --color 1d76db --description "Actively being built, fixed, or verified." --force
gh label create "status:shipped" --color 2ea44f --description "Live on roster.tennis." --force
gh label create "status:not-planned" --color cfd3d7 --description "Reviewed and closed without implementation." --force
gh label create "area:import" --color fbca04 --description "Fixture, roster, CSV, PDF, or image import flows." --force
gh label create "area:schedule" --color 5319e7 --description "Rounds, availability, lineups, fill-ins, and snacks." --force
gh label create "area:results" --color 006b75 --description "Match scores, washouts, statistics, and ladders." --force
gh label create "area:mobile" --color f9d0c4 --description "Mobile layout, touch targets, responsive UI, and accessibility." --force
gh label create "area:account" --color c2e0c6 --description "Sign-in, workspaces, cloud sync, and public schedule sharing." --force
gh label create "bug" --color d73a4a --description "Something is not working as expected." --force
gh label create "enhancement" --color a2eeef --description "New feature or workflow improvement request." --force
```
