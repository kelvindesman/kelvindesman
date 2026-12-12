# Kelvin Desman

[![My 2026 GitHub Wrapped](https://git-wrapped.com/api/github/wrapped-card?username=kelvindesman&theme=0)](https://git-wrapped.com/profiles/kelvindesman)

**AI-native full-stack engineer · Jakarta (UTC+7) · open to remote roles**

I build and run production products end to end with Claude Code as my daily pair. Over nine months I shipped
[LokerDollar](https://lokerdollar.com), a remote-jobs marketplace for Indonesian talent, as its only engineer:
3,000+ merged pull requests, about 98,000 jobs ingested, an AI job-hunt assistant, subscription payments,
and an employer lead desk, all on Cloudflare's edge.

The interesting part isn't the volume. It's the system that lets AI agents ship that fast without breaking
production: merge gates, end-to-end tests, and rules written after each real incident.

---

## Flagship: LokerDollar (Mar 2026 to now)

| | |
|---|---|
| **What** | Marketplace that matches Indonesian job seekers with remote jobs paid in USD, and sells hiring help to employers |
| **Stack** | Next.js 16 · TypeScript · Cloudflare Workers (OpenNext) · D1/SQLite + Drizzle · KV/R2 · Queues · Better Auth · PayPal · Resend · PostHog · Sentry · Playwright |
| **Scale (as of 2026-12-09)** | ~98k jobs ingested · ~1.9k registered users · 1.5k AI job-hunt sessions / 12k chat turns · 6.8k employer leads |
| **Engineering** | 3,000+ merged PRs · 289 tables / 419 migrations · ~4,400 test files incl. 447 Playwright e2e specs · apex app + 8 zone apps + 9 side workers |

**Highlights**
- **AI job-hunt assistant ("Hunt").** A conversational agent that reads a CV, ranks matched jobs, drafts cover letters,
  and practises interviews. I added an eval harness after it refused 56% of cover letters in production; real-input
  replay is now a merge requirement.
- **Subscriptions.** PayPal recurring billing with webhook plus sweep reconciliation, and rupiah-first pricing for local buyers.
- **Ingestion pipeline.** Multi-source job ingestion through queue-driven workers, with dedup, enrichment (skills, salary,
  red flags) and freshness checks. Request path stays under 50 ms CPU inside a 10 MiB worker bundle.
- **Hiring API + MCP server.** Employers and AI agents can query the job and talent data directly.
- **Agent engineering system.** CI merge gate, a PR train, guard scripts (no DB queries in loops, no abandoned promises,
  bundle-size ratchet), and incident-driven rules that make Claude Code output safe to merge daily.

## Open source

- [`lokerdollar-market-data`](https://github.com/kelvindesman/lokerdollar-market-data): weekly open dataset (CC BY 4.0) of USD-paying remote jobs with structured skills and salary ranges
- [`great-sorting-2027`](https://github.com/kelvindesman/great-sorting-2027): data and chart scripts behind a forecast of Indonesia's 2027 job market
- [`warnet-nusantara`](https://github.com/kelvindesman/warnet-nusantara): a 2003 Indonesian internet cafe rebuilt in the browser, with no dependencies and no build step
- [`kong-konga-example`](https://github.com/kelvindesman/kong-konga-example): API gateway starter (47★, 41 forks)

## Also

**Engineering Product Lead, Mindhive** (Nov 2024 to present)
- Planned and ran the migration from end-of-life Vue 2 to Next.js 13, improving performance and SEO
- Took the product to ISO 27001, GDPR and SOC 2 Type I compliance
- Cut AWS cost by up to 30% (ECS and Lambda, RDS Serverless v2, scheduled shutdown of dev environments)
- Introduced product metrics: NPS, session replay and observability

**Fractional CTO / tech advisor, Contra freelance** (Dec 2024 to present). I help founders define MVPs and build
them. Clients include Institut Teknologi Indonesia (student admissions on Next.js, Cloudflare Workers and D1),
DreamGravity (career planner, Vue 2 to Next.js 14 rebuild), Vestifarm (agriculture investment) and Rumbaka
(logistics and inventory).

**Full Stack Engineer, Yuki Tera Akselerasi** (part-time, seasonal). An Indonesian software agency where I build
client projects end to end.

## Before LokerDollar

About ten years across backend, web and infrastructure. Python/Django/FastAPI in banking IT (Bank Mandiri and BSI
officer development programs), full-stack JavaScript, and teaching: BINAR bootcamp mentor, Educative GraphQL course
author, and university lab assistant. Talk: [*Improve Django Quality in Production*](https://www.youtube.com/watch?v=qWr9jslUqZs).
Older open-source work lives under my previous handle, [@vousmeevoyez](https://github.com/vousmeevoyez).

## Contact

[LinkedIn](https://www.linkedin.com/in/klvndsmn) · [X](https://twitter.com/klvndsmn) · [Bluesky](https://bsky.app/profile/kelvindsmn.bsky.social) ·
[dev.to](https://dev.to/vousmeevoyez) · [Medium](https://medium.com/@kelvindesman) · [Stack Overflow](https://stackoverflow.com/users/13133185/kelvin) ·
[Educative](https://www.educative.io/profile/view/5318583590060032) · [Website](https://vousmeevoyez.github.io/)
