# SEO Client Report — a Claude Code & Codex skill for monthly SEO client reporting

> **Status: unreleased.** The skill is written and this repo is private until launch; it has not yet been exercised end-to-end against a live account.

The monthly SEO client report, without the monthly Sunday night. Pull the numbers, write the
narrative, publish a **branded live page** your client actually opens — instead of a PDF that
dies in an inbox.

Built for SEO consultants and agencies who bill for outcomes and have to prove them every month.

## What it will do

- Pull performance data (Search Console, analytics) for the reporting period and
  **compare it to last period** — a number without its delta is noise.
- Lead with what the client cares about: rankings, traffic, leads, revenue — then what
  you did, then what's next. Methodology goes in the appendix, never the opening.
- Turn ranking and traffic movement into charts that survive being screenshot into a
  Slack thread by your client's boss.
- Publish as a **branded live page** on your handle or your own custom domain, so the
  deliverable looks like your agency.
- Keep the format consistent month over month — consistency is what makes a report feel
  like a service rather than a chore.
- Report back **view analytics**, so you know whether the client read it before the call.

## Who it's for

- SEO consultants and freelancers sending recurring monthly reports
- Agencies standardizing client reporting across many accounts
- Anyone who has rebuilt the same slide deck twelve times a year

## Install

```bash
/plugin marketplace add dashaworks/seo-client-report-skill
```

## How it works

Publishes through the **[ReportRoom](https://reportroom.io) MCP server** — the agent fetches
the design system, authors the report, lints it, and publishes to a live URL with analytics
attached. ReportRoom is a hosted service; the skill provisions a free account in-conversation
on first use, and published pages carry a small "Published with ReportRoom" footer credit.
Custom domains are available on Team and Business plans.

## Related skills

- [report-skills](https://github.com/dashaworks/report-skills) — the general bundle,
  including a non-SEO client reporter for status reports, audits and campaign recaps
- [data-room-skill](https://github.com/dashaworks/data-room-skill) — fundraising & M&A data rooms
- [share-as-link-skill](https://github.com/dashaworks/share-as-link-skill) — any AI output → a live URL

## License

MIT — see [LICENSE](LICENSE).
