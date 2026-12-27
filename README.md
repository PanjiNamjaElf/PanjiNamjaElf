<picture>
  <source media="(prefers-reduced-motion: reduce)" srcset="assets/profile-banner.svg#still">
  <img src="assets/profile-banner.svg" alt="Panji Setya Nur Prawira, Senior Software Engineer specializing in Backend Engineering and Multi-Tenant SaaS">
</picture>

[Portfolio][portfolio] · [LinkedIn][linkedin] · [Email][email]

# Panji Setya Nur Prawira

**Senior Software Engineer | Backend Engineering & Multi-Tenant SaaS**

Indonesia · UTC+7

## About Me

I'm Panji Prawira, a software engineer with six years of experience focused on PHP and Laravel. I built REST APIs and asynchronous workflows for a multi-tenant accounting SaaS using MySQL, Redis, and AWS. I worked on secure banking and e-commerce integrations and used production monitoring to investigate errors and improve reliability.

I also contributed to an API documentation interface with React, Inertia.js, and Tailwind CSS. I use AI tools to prototype integrations and draft documentation, then review the output before using it.

## Engineering Impact

- **~40% lower API response times.** Removed N+1 queries, added targeted MySQL indexes, and applied Redis caching to high-traffic accounting endpoints.
- **~70% less background processing time.** Replaced a cron-based scheduler with priority-based processing using Laravel Queues and AWS SQS. Locks and idempotency keys prevented duplicate financial records.
- **~60% less deployment time.** Built Dockerized GitLab CI/CD pipelines and upgraded the production PHP 8 container image.

## Technical Expertise

- **Backend & APIs** · PHP 8.x, Laravel, REST APIs, OAuth2, JWT, webhooks, HMAC verification
- **Data & Performance** · MySQL, Redis, query optimization, database indexing, caching
- **Cloud & DevOps** · AWS S3, AWS SQS, AWS SES, Docker, GitLab CI/CD, Linux, Nginx
- **Quality & Observability** · PHPUnit, Pest, Sentry, Kibana, static analysis, code review
- **Frontend Contributions** · React, Inertia.js, Tailwind CSS
- **AI-Assisted Development** · Codex, Claude Code, Cursor

## Featured Projects

### Portfolio Projects

- **[Client & Contract Management Module](https://github.com/PanjiNamjaElf/client-management-module)** — Models clients and their contracts with validation, role-based access, and a REST API. *Laravel, MySQL, Blade, Docker.*
- **[Firmware Download Platform](https://github.com/PanjiNamjaElf/firmware-download)** — Manages versioned firmware releases and delivers the matching download for a given hardware and software version. *Symfony, EasyAdmin, SQLite, PHPUnit.*
- **[Customer Data Pipeline](https://github.com/PanjiNamjaElf/customer-pipeline)** — Ingests paginated customer data from a mock API into PostgreSQL using idempotent upserts. *Python, Flask, FastAPI, dlt, PostgreSQL, Docker.*
- **[AI Support Ticket Triage](https://github.com/PanjiNamjaElf/triage-hub)** — Queues support tickets for AI classification, priority scoring, and draft replies. *Node.js, Express, BullMQ, Redis, Next.js.*

### Technical Assessments

- **[AI Networking Concierge](https://github.com/PanjiNamjaElf/ai-networking-concierge)** — Matches event attendees using semantic and keyword search, then drafts introductions within a persistent conversation. *NestJS, TypeScript, PostgreSQL, pgvector, OpenRouter.*
- **[Estatein Custom WordPress Theme](https://github.com/PanjiNamjaElf/estatein)** — Builds real-estate listings around a custom property post type and reusable templates. *WordPress, PHP, CSS, Docker.*

## Engineering Focus

- **Multi-tenant architecture and API security** · Tenant boundaries, signed requests, and verified webhooks.
- **Data integrity and asynchronous workflows** · Idempotent writes and queue processing that can be safely retried.
- **Database performance and production reliability** · Targeted indexes, cache invalidation, and structured logging to diagnose production issues.

## Connect

[Explore my portfolio][portfolio] · [Connect on LinkedIn][linkedin] · [Email me][email]

---

*Built with 💜 and a passion for software engineering.*

[portfolio]: https://panjiprawira.dev/
[linkedin]: https://linkedin.com/in/panjinamjaelf
[email]: mailto:panji.prawira.dev@gmail.com
