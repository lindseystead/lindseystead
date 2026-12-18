# Lindsey D. Stead

I build production systems where a wrong answer is expensive — money, trust, or someone’s access to care — and I design the software so the model cannot quietly invent the record.

Full-stack TypeScript on Postgres. I own schema → API → UI → tests → deploy, plus the CRM and automation around it. British Columbia. Founder, Lifesaver Technology.

[CivilProposal](https://www.civilproposal.com) · [HelpKelowna](https://www.helpkelowna.com) · [LinkedIn](https://linkedin.com/in/lindseystead) · [GitHub](https://github.com/lindseystead)

---

## The bar I ship to

These are not slogans. They are invariants in the code.

| Product | What the code refuses to do |
|--------|------------------------------|
| **CivilProposal** | A failed or partial open-data read can never render as “None found.” Only `VERIFIED_ABSENT` may read as a negative. Claim truth is derived from structured fields — never by parsing a resolver’s prose sentence. |
| **HelpKelowna** | Claude may propose listing corrections, but every claim needs a quote, and `groundComparison()` discards any finding whose quote is not on the page. Mismatches land in `verification_changes` for admin review — **nothing is auto-applied** to `resources`. |
| **PDF Autofiller** | `use_semantic_inference=False` and `allow_partial=False` by default on the library, CLI, and API. AI-mapped fields are listed in `ai_assisted_fields` (and response headers) so a wrong route is visible. |
| **HelpKelowna guidance UI** | A Vitest suite walks every guidance card and fails the build if a phone, hours, price, or email is hardcoded — facts must come from the verified listing, not drift in JSX. |

That is the hiring pitch: I treat applied AI as a draft layer sitting on top of deterministic software, with tests that encode the trust rules.

---

## Selected work (with code-level proof)

### [CivilProposal](https://www.civilproposal.com) — site intelligence + proposals for Canadian civil engineering
An address becomes a sourced site report across a **34-dataset registry** (zoning, OCP, floodplain, contaminated sites, seismic, wildfire, servicing, …). Stage 1 resolves open-data evidence with provenance; stage 2 drafts proposal text for an engineer to edit. Failed sources become `SOURCE_FAILED` / “Temporarily unavailable,” not a clean negative. Degraded runs are honest about gaps. Prompt-injection patterns in user/RFP text are neutralized before they hit the model. Pursuit quota slots are reserved then refunded if a job never queues.

Stack I own: React, Express, Drizzle, Postgres (RLS), Stripe, Fly + Supabase. **~1,100 test files**, 100+ SQL migrations, CI on schema drift and RLS session behavior.

### [HelpKelowna](https://www.helpkelowna.com) — free community directory (Kelowna region)
People looking for food, housing, health, and crisis services get listings that survive a three-layer verification cycle: Google Places, website scrape + grounded Claude comparison, then org email when automation cannot confirm. Dead links, redirects, and TLS-chain false “dead” sites are classified carefully so a browser-working site is not falsely marked gone. Curator decisions and rejected findings are remembered so the same noise does not re-flood the queue every week. Change history lives in an on-repo `audit-trail/`.

Built and operated under Lifesaver Technology. React, Express, Drizzle, Postgres, Railway.

### [PDF Autofiller](https://github.com/lindseystead/ai-pdf-autofiller) — open-source AcroForm fill
Python library / CLI / Docker API. Deterministic aliases and synonyms first (`find_deterministic_match`). Optional semantic inference is opt-in and reported. Strict fills refuse to write when required fields are missing unless `allow_partial` is set. CI: **pytest with `--cov-fail-under=85`**.

16★ · [Playground](https://lindseystead.github.io/ai-pdf-autofiller/)

### [Food bank check-in](https://github.com/lindseystead/foodbank-checkin-system) — day-of kiosk for a not-for-profit front desk
Seven locales (`en`, `es`, `fr`, `zh`, `hi`, `ar`, `pa`), 48px touch targets, Link2Feed CSV import for staff, and landing page clears leftover PII from `sessionStorage` so abandoned sessions do not leak into the next visitor. Public repo is the UI; API stays private.

[Kiosk](https://foodbank-checkin-tan.vercel.app/) · [Staff](https://foodbank-checkin.vercel.app/login) (`admin@example.com` / `testing123`)

---

## Around the products

Service businesses: WordPress/React sites → GoHighLevel, n8n, Twilio, Vapi so leads book without retyping. Same rule — a person signs off when a draft could hurt someone.

Also building: **Operator** (grounded replies from business facts + docs; consequential actions wait) and **FillOnce** (encrypted browser vault for form autofill).

Open source merges: [Memori #231](https://github.com/MemoriLabs/Memori/pull/231) (Azure OpenAI multi-turn ingestion). Docs: [openapi-typescript #2537](https://github.com/openapi-ts/openapi-typescript/pull/2537), [Trigger.dev #2680](https://github.com/triggerdotdev/trigger.dev/pull/2680).

---

## Stack

TypeScript · React · Next.js · Node · Zod · Vitest · Playwright · PostgreSQL · Drizzle · Supabase · Stripe · Docker · GitHub Actions · Fly · Railway · Python / FastAPI · Expo · n8n · GoHighLevel · Vapi

Background in Computing Science, Health Science, and Psychology — privacy, accessibility, and evidence show up as architecture, not a slide.

**Open to full-time and selective contract.** Best contact: [LinkedIn](https://linkedin.com/in/lindseystead).
