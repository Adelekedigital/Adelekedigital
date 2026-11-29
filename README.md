### Hi, I'm Ibrahim 👋

**Product Engineer · Socio-Technical Research.** I build products that put people and communities first.

I work at the intersection of product management, software engineering, and human-centered research, turning what I learn from users and data into systems people rely on. My "why" is simple: build technology that widens access to opportunities.

#### Research interests

- **Human–Computer Interaction (HCI).** Interactive systems, user experience design, and how people work with technology.
  - AI guidance that widens access to education for first-generation and African graduate applicants
  - Trustworthy AI: when an AI should propose and a person should decide
- **Computational Social Science.** Proposing and testing social theories with data and computation.
  - Mentorship networks and access to opportunity
  - Technology and local economies: how small businesses compete online
- **Privacy and Information Economics.** How personal information is exposed, managed and valued.
  - Information asymmetry in graduate admissions and scholarship funding
  - Privacy-preserving design, such as search that needs no personal data

#### What I'm building

**[EduFurther](https://edufurther.org)** · *Co-founder & Lead Engineer*\
Connects African and first-generation students applying to graduate school abroad with mentors worldwide and scholarships they can trust. I rebuilt it from a low-code prototype into production services: **1,300+ users, 1,235+ mentorship bookings**.\
[Core API](https://github.com/Edufurtherhq/edufurtherbe) · [Web app](https://github.com/Edufurtherhq/edufurther-app) · [Scholarship Finder](https://scholarships.edufurther.org) · [AI Router](https://github.com/Edufurtherhq/edufurtherai-be)

<details>
<summary><b>How it's built</b></summary>

- **Core API** (FastAPI, PostgreSQL): booking, sessions, mentor matching, messaging, credits, admin and analytics across 185 endpoints.
- **Web app** (Next.js, React): mentee, mentor and admin experiences, with a page-weight budget enforced in CI.
- **Scholarship Finder**: anonymous search with no account and no personal data. 99 verified scholarships from 63 providers in 13 countries, each checked against the provider's own page.
- **AI Router**: one gateway for every model call: 9 tasks across 3 products, with per-task model choice, signed service tokens, limits and metadata-only telemetry.
- **Research agent** (LangGraph): gathers evidence for scholarship records and proposes changes for a person to approve. *It proposes; it never decides.*
- **Credits ladder**: mentees earn credits by onboarding, attending a session and inviting a peer, backed by push notifications, emails and quiet-member alerts.

~2,700 commits · 1,337 merged PRs · ~12,900 automated tests · 129 migrations · 32 architecture decision records

</details>

<details>
<summary><b>Research in practice</b></summary>

- **Evaluating an AI agent before trusting it.** Ran the research agent in shadow mode on 101 live scholarship candidates. Adding web search raised how often it found the official source from 25.7% to 65.3%, and nothing was written without review.
- **Auditing coverage with synthetic users.** Tested scholarship matching with 50 synthetic student profiles. Missing field metadata in 72 of 99 records led me to redesign the taxonomy and verification pipeline.
- **Questioning a metric before building on it.** The legacy "mentor absent" rate was inflated: sessions on mentors' own video links showed 59% absent vs ~18% on platform links. I moved attendance to measured video presence before building any reliability score on it.
- **Privacy by design.** Link visits and shares are counted with a random key deleted after each day. No user id, IP address or user agent is stored.

</details>

**SlateUp** · *Product Engineer, Backend & AI*\
Migrated a live B2B staffing product off a low-code platform onto FastAPI and Next.js, alongside worker–job matching, an AI support agent and two-way SMS.

<details>
<summary><b>How it's built</b></summary>

- **Migration**: led the move off the low-code platform, with the core pipelines built in four weeks. 40,000+ records (6,300+ candidates, 21,000+ work histories, 6,000+ applications) moved through 35 import and backfill pipelines, with a reversible per-record cutover that kept the platform live throughout.
- **Worker communication**: shipped two-way SMS and a worker support inbox to production.
- **Reliability**: fixed a connection-pool deadlock under peak load; the next peak ran 11,298 requests with zero pool errors.

470+ merged PRs · 130+ database migrations

</details>

<details>
<summary><b>Research in practice</b></summary>

- **Testing whether a score means anything.** Co-led a matching study: high-confidence matches were applied to about 22× as often as low-confidence ones. We then shipped a confidence floor: 608 matches on the first run, none below it.
- **Evaluating a support agent before trusting it.** Built the evaluation for SlateUp's support agent: OpenAI vs. Gemini benchmarks, a daily conversation simulator, and code checks that every quote it acts on is the person's own words.

</details>

**[Chimr](https://chimr.co)** · *Founder, in stealth*\
AI for local businesses. More soon.

#### Product & research impact

**EduFurther**
- Migrated **1,300+ users, 1,235+ bookings and 789 profile images** off the low-code platform with zero downtime and zero data loss, verified by **21 of 21** reconciliation checks.
- Raised onboarding completion from **30% to 80%** through user interviews and PostHog funnel analysis.
- Ran the research agent in shadow mode on **101 live scholarship candidates**: adding web search raised how often it found the official source from **25.7% to 65.3%**.

**SlateUp**
- Led the migration off a low-code platform in **four weeks**: **40,000+ records** through **35 pipelines**, with a reversible per-record cutover that kept the platform live.
- Co-led a matching study showing the confidence score separated application rates **~22×**, then shipped a confidence floor: **608 matches** on the first run, **none below it**.
- Fixed a connection-pool deadlock under peak load; the next peak ran **11,298 requests with zero pool errors**.

**JobMap & earlier**
- Automated VMS-to-ATS staffing pipelines across **150+ healthcare facilities**, cutting job data-entry errors from **10% to under 1%**, scaling daily postings **12x** (20 to 250+) and saving **$40K a year**.
- Led a Stripe payments integration on a non-fintech platform that brought in over **$50,000** in donations, and grew a student startup in Nigeria to over **₦5 million** in revenue.

#### Open source

- [pyloops #30](https://github.com/doctorgpt-corp/pyloops/pull/30) (merged): added transactional-variable lookup to the Loops Python SDK.

#### Stack

**Build:** Python · FastAPI · SQLAlchemy · PostgreSQL · TypeScript · Next.js · React · Playwright

**AI:** LiteLLM · LangGraph · Langfuse · OpenAI · Gemini · pgvector · Weaviate

**Infra:** Vercel · Railway · GitHub Actions · QStash · Redis · Sentry

**Product & research:** PostHog · Mixpanel · SPSS · Figma · Linear

#### Get in touch

Open to partnerships and speaking.
