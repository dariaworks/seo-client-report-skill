# SEO Client Report — a Claude Code & Codex skill for monthly SEO client reporting

> **Status: in development.** The skill content is not published yet. This repo reserves the
> home for it; the canonical bundle lives at [report-skills](https://github.com/dashaworks/report-skills).

The monthly SEO client report, without the monthly Sunday night. Pull the numbers, write the
narrative, publish a **branded live page** your client actually opens — instead of a PDF that
dies in an inbox.

Built for SEO consultants and agencies who bill for outcomes and have to prove them every month.

## What it will do

- Pull performance data (Search Console, analytics) for the reporting period and
  **compare it to last period** — a number without its delta is noise.
- Lead with what the client cares about: rankings, traffic, leads, revenue — then what
  you did, then what's next. Methodology goes in the appendix, never the opening.
- Publish as a **branded live page** on your handle or your own custom domain, so the
  deliverable looks like your agency, not a generic export.
- Keep the format consistent month over month — consistency is what makes a report feel
  like a service rather than a chore.
- Report back **view analytics**, so you know whether the client read it before the call.

## Who it's for

- SEO consultants and freelancers sending recurring monthly reports
- Agencies standardizing client reporting across many accounts
- Anyone who has rebuilt the same slide deck twelve times a year

## Install

Part of the [report-skills](https://github.com/dashaworks/report-skills) family. Once published:

```bash
/plugin marketplace add dashaworks/seo-client-report-skill
```

Reporting on more than SEO? The bundle includes the general-purpose
[client-reporter](https://github.com/dashaworks/report-skills) for status reports, audits,
and campaign recaps: [`dashaworks/report-skills`](https://github.com/dashaworks/report-skills).

## How it works

Publishes through the **ReportRoom MCP server** — the agent fetches the design system,
authors the report, lints it, and publishes to a live URL with analytics attached.
Custom domains are available on Team and Business plans. See [reportroom.io](https://reportroom.io).

## License

MIT — see [LICENSE](LICENSE).
