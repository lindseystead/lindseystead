# Lindsey D. Stead

I build software that has to be right in public.

Site intelligence for land development. A community directory people rely on when they need help. A food-bank kiosk that has to work in seven languages for a vulnerable population. Contractor sites, CRMs, and voice agents that book real appointments.

**The pattern:** I own the product end to end — schema, API, UI, tests, deploy, and the automations around it. When AI is involved, it drafts. Deterministic code and a person decide what enters the record.

Founder of [Lifesaver Technology](https://www.helpkelowna.com). Based in British Columbia. [LinkedIn](https://linkedin.com/in/lindseystead) · [GitHub](https://github.com/lindseystead)

---

## Why teams hire me

Most “AI features” are a prompt with a UI. That is not what I ship.

I build systems where a wrong answer costs money, trust, or someone’s access to care — so the architecture assumes the model can be wrong. Claims need sources. Scraped facts get verified against the page. Drafts wait for a human. Failed data sources show up as gaps, not invented certainty.

If you need someone who can take a messy domain, design the data model, ship the product, and keep AI on a leash — that is the work.

---

## Products I built and run

### [CivilProposal](https://www.civilproposal.com) — site intelligence + proposal software for Canadian civil engineering
An address becomes a sourced site report from federal, provincial, and municipal open data. Zoning, servicing, hazards, environment — each finding keeps its publisher and date. Gaps stay gaps. Engineering firms use that report to scope services, set a fee, and generate an editable proposal draft for human review before it goes out.

Full stack I own: React, Express, Drizzle, Postgres, Stripe, Fly + Supabase, CI that includes schema and RLS checks.

### [HelpKelowna](https://www.helpkelowna.com) — free community resource directory (Kelowna region)
Residents find food, housing, health, and support services without gambling on an unverified scrape. A verification pipeline (site checks, Places, outreach, curator review) only keeps a claim when the quoted evidence is still on the page. Rejects go to a change log — not quietly into the live directory.

Built and operated under Lifesaver Technology. React, Express, Drizzle, Postgres.

### [Food bank check-in](https://github.com/lindseystead/foodbank-checkin-system) — day-of operations for ~130 visits
Replaced paper lists at a not-for-profit food bank front desk. Multilingual kiosk (7 languages), staff dashboard, Link2Feed CSV import, short retention for day-of appointment rows. Designed for PII, large touch targets, and a desk that cannot afford downtime.

[Kiosk demo](https://foodbank-checkin-tan.vercel.app/) · [Staff demo](https://foodbank-checkin.vercel.app/login) (`admin@example.com` / `testing123`)

### [PDF Autofiller](https://github.com/lindseystead/ai-pdf-autofiller) — open-source document automation
Fill AcroForm PDFs from JSON as a library, CLI, or self-hosted API. Deterministic field aliases first; optional AI stays off unless you turn it on. Built for n8n/Zapier and apps that need a fill report, not a black box.

16★ · [Playground](https://lindseystead.github.io/ai-pdf-autofiller/) · Python, FastAPI, Docker

---

## Also in the shop

**Service-business systems** — WordPress/React sites wired into GoHighLevel, n8n, Twilio, and Vapi voice agents so leads book and land in the CRM without retyping. A person signs off when a draft could hurt someone.

**Operator** — paste a customer request; the system classifies it, checks business facts, retrieves the company’s own docs, and proposes a grounded reply. Consequential actions wait for a human.

**FillOnce** — privacy-first form autofill (encrypted browser vault, mapping review, PDF/DOCX) for people tired of retyping the same details.

---

## Open source

- [Memori #231](https://github.com/MemoriLabs/Memori/pull/231) — merged fix for multi-turn conversation ingestion on Azure OpenAI
- [openapi-typescript #2537](https://github.com/openapi-ts/openapi-typescript/pull/2537) · [Trigger.dev #2680](https://github.com/triggerdotdev/trigger.dev/pull/2680)

---

## Stack I ship with

**Product** — TypeScript, React, Next.js, Node, Zod, Vitest, Playwright  
**Data** — PostgreSQL, Drizzle, Supabase  
**Ship** — Docker, GitHub Actions, Stripe, Fly, Railway  
**Also** — Python / FastAPI · React Native (Expo) · n8n · GoHighLevel · Vapi

---

## Background

Computing Science, Health Science, and Psychology — which is why privacy, accessibility, evidence, and human risk show up in the architecture, not as an afterthought.

Open to full-time roles and selective contract work. Best contact: [LinkedIn](https://linkedin.com/in/lindseystead).
