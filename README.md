# Tennis Roster Feedback & Status

Welcome to the public feedback and status tracker for **[Tennis Roster](https://roster.tennis)**.

Whether you manage a junior, senior, or mid-week team, this is the place to report bugs, suggest workflow improvements, and follow progress on upcoming fixes and features.

---

## How to share feedback

You have two easy options:

1. **Public tracker (right here)** — Open a [Bug Report](../../issues/new?template=bug_report.yml) or [Feature Request](../../issues/new?template=feature_request.yml) so you can track its status directly and let other captains add context or upvote.
2. **In-app bug report (private)** — While signed in to [roster.tennis](https://roster.tennis), open **Settings → Help improve Tennis Roster → Report a bug**. In-app reports stay private and allow you to attach an optional screenshot that you review before sending.

> **Privacy reminder:** This repository is public. Please never post private player phone numbers, personal email addresses, home addresses, or unredacted roster exports in public issues or screenshots.

---

## How status tracking works

Every public issue moves through a small, transparent set of status labels so you always know where things stand:

```text
Triage  →  Planned  →  In Progress  →  Shipped
```

| Status | Label | What it means |
| --- | --- | --- |
| **Triage** | `status:triage` | Newly received. We are reviewing the report, reproducing bugs, or clarifying details. |
| **Planned** | `status:planned` | Accepted and queued for an upcoming release. |
| **In Progress** | `status:in-progress` | Actively being built, fixed, or tested. |
| **Shipped** | `status:shipped` | Live on [roster.tennis](https://roster.tennis). Refresh the app if you don't see it yet. |
| **Not Planned** | `status:not-planned` | Reviewed and closed without implementation (with a brief explanation). |

See [LABELS.md](./LABELS.md) for the full list of status, area, and type labels.

---

## Tips for great bug reports

- **Say what you were trying to do** (for example, "Assigning a fill-in on Round 7" or "Entering a washout result").
- **Include your device and browser** (for example, iPhone Safari, Android Chrome, or Desktop Chrome).
- **Blur or crop personal details** before attaching any screenshot to a public issue.
- **Check existing issues first** — if someone already reported the same issue, add a 👍 reaction or a comment with extra detail rather than opening a duplicate.

---

## Documentation

- [LABELS.md](./LABELS.md) — Public status, area, and type label guide.
- [docs/SYNC_ARCHITECTURE.md](./docs/SYNC_ARCHITECTURE.md) — How private engineering status updates are safely mirrored to this public tracker without exposing private code or personal data.
