# Private-to-Public Sanitized Sync Architecture

This document explains how **Tennis Roster** separates public user feedback from private engineering operations, and how a **one-way, sanitized mirror** can keep captains informed without ever exposing source code, customer data, or raw attachments.

---

## Design goals

1. **Zero public leakage of private data** — Private engineering details, customer emails, player names, diagnostic query strings, stack traces, internal error-tracker links, and uploaded screenshots never cross into this public repository.
2. **Clear visibility for captains** — Reporters can follow progress (`status:triage` → `status:planned` → `status:in-progress` → `status:shipped`) without needing access to the private source repository.
3. **Strict trust boundary** — Public issue content is always treated as untrusted user input and never triggers automated code changes or privileged workflows in the private repository.

---

## Trust boundary & data flow

```mermaid
flowchart LR
  subgraph Public["Public Feedback Tracker (this repo)"]
    PI[Public Bug / Feature Issue]
    PS[Public Status & Area Labels]
    PR[Sanitized Release Update Comment]
  end

  subgraph Private["Private Engineering & Diagnostics"]
    INAPP[In-App Private Bug Report]
    TRIAGE[Private Engineering Issue]
    GATE{Opt-in public-status label\n& sanitized summary}
  end

  INAPP -->|Private diagnostics & reviewed screenshot| TRIAGE
  PI -.->|Manual or human-reviewed triage reference| TRIAGE
  TRIAGE --> GATE
  GATE -->|One-way sanitized sync\nallowlisted fields only| PS
  GATE -->|Optional curated release note| PR
```

---

## Inbound feedback channels

### 1. Public issues opened directly here
- Captains submit reports using the structured issue forms in `.github/ISSUE_TEMPLATE/`.
- Forms include explicit privacy reminders and a confirmation checkbox to avoid posting player phone numbers, personal emails, or unredacted screenshots.
- New issues start with `status:triage`.

### 2. Private in-app bug reports (from `roster.tennis`)
- Signed-in captains can submit private bug reports directly inside the app with optional, user-reviewed screenshots and stripped diagnostic context (page path without query strings or fragments, viewport size, and browser).
- In-app reports are ingested only into private tracking systems. They are **never** automatically copied verbatim into this public repository.
- If an in-app report leads to a broadly relevant bug fix or feature worth tracking publicly, a maintainer opts in by writing a human-reviewed, PII-free summary and linking a public tracker issue.

---

## One-way sanitized mirror contract

When a private engineering workflow updates a linked public issue, it enforces a strict **allowlist** of fields that may leave the private boundary.

### Allowlisted (safe to sync outward)
- **Public status label** — Exactly one of `status:triage`, `status:planned`, `status:in-progress`, `status:shipped`, or `status:not-planned`.
- **Public area & type labels** — From the documented taxonomy in [`LABELS.md`](../LABELS.md).
- **Curated public title & summary** — Explicitly written or reviewed for public visibility, containing no user-specific data.
- **Sanitized resolution note** — Short, captain-friendly release note when moving to `status:shipped` or explanation when moving to `status:not-planned`.
- **Opaque correlation marker** — A non-sensitive public reference ID (never an internal error-tracker ID, database ID, or private commit hash).

### Denylisted (never mirrored to public)
- Raw in-app report text or unredacted user messages.
- Reporter names, email addresses, account IDs, or workspace identifiers.
- Uploaded screenshots, attachments, or attachment URLs.
- Internal error-tracker URLs, org/project slugs, event IDs, or stack traces.
- Private commit SHAs, branch names, file paths, PR diffs, or internal code comments.
- Environment variables, tokens, deployment URLs, or infrastructure identifiers.

---

## Security & operational safeguards

- **Opt-in only**: Private engineering issues must explicitly carry an opt-in marker (such as a `public-status` label and a dedicated sanitized public summary section) before any mirror job touches this repository.
- **Least-privilege credentials**: The sync job runs inside the private repository using a fine-grained token scoped **only** to `Issues: Read and write` on this public repository. This public repository holds **no** secrets or tokens pointing back to private repositories.
- **Idempotent updates**: The sync job updates existing status labels in place (removing superseded `status:*` labels before adding the new one) rather than spamming duplicate comments.
- **Prompt-injection & abuse boundary**: Public issue bodies and comments are untrusted external input. Automation must never pass public issue text into privileged shell commands, secret-bearing jobs, or unreviewed code-generation pipelines.
- **Auditability**: Every outbound sync payload can be previewed in dry-run mode and scanned for email patterns, URLs, and sensitive tokens before writing to the public tracker.
