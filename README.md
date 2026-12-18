# Lindsey D. Stead

Full-stack developer in British Columbia. I ship TypeScript products on Postgres — schema, API, UI, tests, and deploy — and the sites, CRM, and automations that feed them.

**Through-line:** when a model is in the product, ordinary code decides what is allowed to stick. Claims need sources. Drafts need a person.

Open to full-time and contract work. Reach me through [GitHub](https://github.com/lindseystead).

---

## Selected work

### [CivilProposal](https://www.civilproposal.com) — municipal proposal software
Operators assemble proposals from municipal and climate data. Dataset resolvers run in code; every claim stores its source. OpenAI drafts sections for human review. Stripe handles billing.

`React` · `Vite` · `Express` · `Drizzle` · `Postgres` · `Stripe` · Fly (Toronto) + Supabase (Montreal)

### [HelpKelowna](https://www.helpkelowna.com) — community resource directory
People find local services without trusting an unverified scrape. A verification job keeps a claim only when the quoted sentence is on the page; rejected claims go to a change log, not the live record.

`React` · `Express` · `Drizzle` · `Postgres`

### [PDF Autofiller](https://github.com/lindseystead/ai-pdf-autofiller) — fill AcroForm PDFs from JSON
Library, CLI, and self-hosted API. Deterministic field aliases first; the model path stays off unless an API key is set. CI enforces coverage. [Playground](https://lindseystead.github.io/ai-pdf-autofiller/)

`Python` · `FastAPI` · `Docker` · 16★

### [Food bank check-in](https://github.com/lindseystead/foodbank-checkin-system) — day-of kiosk + staff dashboard
Seven-language kiosk and staff UI for appointment check-in. Public repo is the front end; API and migrations stay private. [Demo](https://foodbank-checkin-tan.vercel.app/)

`TypeScript` · `React` · `Vite`

---

## Automation systems

I wire WordPress and React sites into GoHighLevel, n8n, and inbound voice (Vapi) so leads book, reschedule, and land in the CRM without a human retyping them. A person signs off when a draft could hurt someone.

`n8n` · `GoHighLevel` · `Vapi` · `Twilio` · `HubSpot` · `WordPress` · `Next.js`

---

## Open source

- [Memori #231](https://github.com/MemoriLabs/Memori/pull/231) — merged fix for multi-turn conversation ingestion on Azure OpenAI
- Docs: [openapi-typescript #2537](https://github.com/openapi-ts/openapi-typescript/pull/2537) · [Trigger.dev #2680](https://github.com/triggerdotdev/trigger.dev/pull/2680)

---

## Stack

| Area | Tools |
|------|--------|
| Product | TypeScript, React, Next.js, Node.js, Zod, Vitest, Playwright |
| Data | PostgreSQL, Drizzle, Supabase |
| Ship | Docker, GitHub Actions, Stripe |
| Also | Python, FastAPI · one React Native app (Expo) |
