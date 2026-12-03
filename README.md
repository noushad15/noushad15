### Hi, I'm Noushad 👋
 
**Lead Software Engineer · Backend, Data & AI Platforms · Dortmund, Germany**
 
I build the backend systems products run on: APIs, data pipelines, cloud infrastructure, and AI agents that do real work in production. For the past three years I've led backend and platform engineering at **Cogwheel Analytics**, a hospitality analytics platform. I joined early and grew into the lead role as the product and team scaled. Outside work I build and run my own products, listed below, all under my [ShahraanSadeed](https://github.com/ShahraanSadeed) organisation.
 
- 🏗️ **Backend & platform:** Python, FastAPI, Django, PostgreSQL, Celery, Redis, Docker, Kubernetes (EKS), AWS
- 📊 **Data:** ETL/ELT pipelines, dbt, data quality and testing, analytics backends
- 🤖 **AI engineering:** multi-agent systems, tool-calling agents, MCP servers, Claude / OpenAI integration, LLM cost tracking
- 🔁 **Delivery:** GitHub Actions CI/CD, self-hosted runners, security gates (Snyk, Trivy), Prometheus & Grafana
---
 
## 🚀 Products I build and run
 
### 🤖 AICEO: an AI company that runs my projects
A multi-agent "company operating system". A CEO agent delegates to department-head agents, which delegate to worker agents. Together they plan, code, test and ship across all my products. I take part through a single inbox, where agents bring me only the decisions that need a human. Every agent works from goals, rules and decisions written down in the repo, so nothing important lives in chat history.
`Python` `FastAPI` `Next.js` `PostgreSQL` `Claude` `Docker`
 
### 📮 [InkPigeon](https://inkpigeon.com): email delivery infrastructure
A transactional and marketing email platform, like a small Mailgun or SendGrid, built and operated solo. Customers send through an API or SMTP, and InkPigeon handles queuing, delivery, bounces, abuse reports, webhooks and billing.
- Modular monolith with a PostgreSQL `SKIP LOCKED` job queue, so it needs no separate message broker
- Its own SMTP sending and receiving stack, IP-pool management, and bounce and complaint parsing
- Stripe billing, Prometheus/Grafana monitoring, 55 backend test modules, and CI that runs a real end-to-end mail test
`FastAPI` `PostgreSQL` `Next.js` `Docker` `Stripe` `Prometheus`
 
### 🧩 [Intelect](https://intelect.ai): multi-tenant CRM for businesses running ads
White-label lead management: each client business gets its own subdomain, branding, team and sales pipeline. All tenants share one database, and isolation is enforced twice, in the ORM and with PostgreSQL row-level security. The tests run as a non-superuser role, so the database itself is shown to block cross-tenant reads. It also includes a support console with impersonation, per-tenant backups and wildcard TLS. It is becoming the main product, with an AI-agent layer on the way.
`FastAPI` `SQLAlchemy 2` `PostgreSQL RLS` `Next.js 14` `Caddy`
 
### 🛠️ [Toolbeam](https://toolbeam.app): a platform of small web tools
Independent tool microservices (QR codes, HTML→PDF and more) behind one gateway and one frontend. Adding a new tool means adding one container, not rebuilding the platform.
`FastAPI` `Traefik` `Next.js` `Redis` `PostgreSQL`
 
### 🛍️ Appify: Shopify apps monorepo
One shared server and core for a family of Shopify apps, with one folder per app. The first app is **Cartweave**, which syncs Shopify orders into Notion, with ClickUp and Monday connectors planned as adapters on the same sync engine. Its design rule is "never lose an order", backed by queue workers and documented infrastructure decisions.
`TypeScript` `Node.js` `Queues` `Shopify API`
 
### 🎓 [Academy of Skills](https://academyofskills.org) & [CPDQC](https://cpdqc.com): e-learning platform migrations
I migrated two education sites from WordPress/WPLMS to a modern stack. The migration is a reproducible pipeline that moves the WordPress data into a clean PostgreSQL schema. CPDQC is a CPD accreditation hub where training providers and trainers get their courses certified.
`Next.js` `FastAPI` `PostgreSQL` `Data migration` `GitHub Actions`
 
---
 
## 🧠 AI & developer tooling
 
| Project | What it actually does |
|---|---|
| **ClickUp → GitHub coding agent** | Reads tasks from a ClickUp list, clones the right repo, writes the code with an LLM tool-calling loop, runs the tests and opens a pull request. Switches between Claude and OpenAI, ships as an MCP server and records the cost of every task. |
| **Autonomous Claude Code pipeline** | Runs Claude Code sessions per project, driven by `TASKS.md` files. Hooks enforce "tests must pass before push", and I can monitor and steer sessions from my phone. |
| **Self-hosted runners** | GitHub Actions runners on my own VPS for every repo in my organisation, so CI costs nothing in Actions minutes. |
| **Auto Claim AI** | Insurance-claim processing: OCR and NLP extract data from claim PDFs and images, then LangChain agent workflows check and route the claim. |
 
---
 
## 💼 Professional work (private repos)
 
Most of my day-to-day code is in private company repositories, so it shows up here only as private contributions. Highlights at Cogwheel Analytics:
 
- Led backend development of a multi-module hospitality analytics platform (1,000+ commits, 2023–present)
- Wrote most of the staging CI/CD pipeline: EKS/ECR deploys with a Snyk + Trivy security gate
- Initiated and led the LLM-generated analytics reports feature in production
- Led an ETL modernisation spike with dbt, built around measurement and regression tests for silent failures
Happy to walk through the architecture and code of any of these in a conversation.
 
<details>
<summary>🗂️ Earlier projects</summary>
- **EmailAPP**: multi-tenant email-marketing backend (campaigns, scheduling, stats); the idea that grew into InkPigeon
- **Email Agent**: FastAPI service for AI-assisted email handling
- **REED data**: scrapers and analysis of course-provider data from Reed.co.uk
- **local_llm**: experiments running LLMs locally
- **Python video course**: lesson notebooks, narration and slides for a Python course I'm producing
</details>
---
 
🌐 [noushadhossain.com](https://noushadhossain.com) · 💼 [LinkedIn](https://www.linkedin.com/in/YOUR-HANDLE) · ✉️ sourav1023@gmail.com
 
<sub>B.Sc. EEE (2nd major CSE), SUST · 4 IEEE publications · English C1 · German B1 (learning)</sub>
 
