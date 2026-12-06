# GitHub Issues, Labels & Discussions Configuration — `rankora-support`

This document defines the moderated community structure for `rankora-support`.

> [!WARNING]
> **Moderation Gate:** Do **NOT** activate public GitHub Discussions until the category structure below is configured in **Settings → Features → Discussions** and maintainers are actively monitoring notifications. Disable unguided default categories (`General`, `Polls`, `Show and tell`) so discussions remain scoped and moderated.

---

## 1. GitHub Discussions Categories (Manual UI Setup Required)

GitHub's REST/GraphQL API does not support creating or deleting Discussion categories programmatically; configure these exact 4 categories in **Repository Settings → Discussions**:

| Category | Format | Answerable | Purpose | Template File |
| --- | --- | --- | --- | --- |
| **Announcements** | Announcement (maintainers only) | No | Official release notes (`1.0.0.1`, future releases), certification updates, and known-issue advisories | *(Maintainer posts only)* |
| **Q&A** | Question / Answer | **Yes** | Setup help, field binding (`Category`, `Period`, `Values`, `Theme Mode`), RTL/Arabic configuration | `.github/DISCUSSION_TEMPLATE/q-a.yml` |
| **Troubleshooting & Workarounds** | Question / Answer | **Yes** | Host behavior, sorting (`Sort by column`), `No data` (`0` rank), contrast tuning, format migration | `.github/DISCUSSION_TEMPLATE/troubleshooting-workarounds.yml` |
| **Ideas** | Open-ended discussion | No | Feature requests and reporting workflow enhancements | `.github/DISCUSSION_TEMPLATE/ideas.yml` |

**Recommended defaults to disable/delete in UI:** `General`, `Polls`, `Show and tell` (keeps community channels focused and prevents unmoderated off-topic threads).

---

## 2. Issue Templates (`.github/ISSUE_TEMPLATE/`)

- `config.yml`: `blank_issues_enabled: false` + contact routing to Q&A Discussions, `https://staxam.com/support/`, and confidential email `mailto:support@staxam.com`.
- `bug-report.yml`: Reproducible defect intake with required version (`1.0.0.1` / `1.0.0.0`), Power BI host (`Desktop` / `Service` / etc.), language/direction (`LTR` / `RTL`), bound field names/types, synthetic reproduction steps, and mandatory privacy confirmation.
- `feature-request.yml`: Reporting task intake with documented-limitations check and synthetic example.
- `documentation-issue.yml`: English/Arabic documentation, link, or translation accuracy feedback.

---

## 3. Repository Labels (`.github/labels.yml`)

Applied automatically via `publish-to-github-org.ps1` / `gh label create`:

- `product: rankora` (`#0F56CE`)
- `bug` (`#D73A4A`), `enhancement` (`#A2EEEF`), `documentation` (`#0075CA`), `known-issue` (`#FBCA04`), `question` (`#D876E3`)
- `triage` (`#EDEDED`), `needs-repro` (`#E4E669`), `confirmed` (`#0E8A16`), `duplicate` (`#CFD3D7`), `wontfix` (`#FFFFFF`), `invalid` (`#E4E669`)
- `area: arabic-rtl` (`#5319E7`), `area: formatting` (`#1D76DB`), `area: playback` (`#006B75`), `area: data-loading` (`#B60205`), `host: desktop` (`#C2E0C6`), `host: service` (`#FEF2C0`), `privacy-redacted` (`#000000`)
