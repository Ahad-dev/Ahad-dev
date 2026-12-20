# Muhammad Ahad

**Full-stack engineer.** I design and ship production web applications end to end: the data model, the API, the interface, and the server they run on.

Most of my work is in TypeScript: Next.js on the front end, NestJS and PostgreSQL behind it, plus queues, realtime and LLM features where the product needs them. I also build fast, motion-led websites for businesses.

[Portfolio](https://ahad-se-me.vercel.app) · [LinkedIn](https://www.linkedin.com/in/ahadmuzaffar/) · [Email](mailto:muhammadahad211126@gmail.com)

---

## Currently building

### Domexa

A WhatsApp-first, AI-assisted CRM for real-estate agencies. Buyers and sellers message the agency on WhatsApp. Domexa qualifies each lead with an LLM assistant, matches it to listings, books viewings and runs follow-ups, while the agency team works from a realtime dashboard.

- **Scale:** 156 REST endpoints, 38 screens, 21 realtime events, 2,800+ automated tests.
- **Stack:** NestJS · Prisma · PostgreSQL · BullMQ + Redis · Socket.io · Claude API · Next.js · TanStack Query · Zustand.
- **Operations:** OpenTelemetry and Langfuse tracing, Sentry, Prometheus metrics, structured logging with Pino.

[Live](https://domexa-two.vercel.app)

### EpiCar

A multi-tenant platform for car-rental companies. It covers fleet, bookings, branches, maintenance, customers and Stripe billing, with a platform admin console.

- **Stack:** NestJS · Prisma · PostgreSQL (Neon) · Next.js · TanStack Query and Table · React Hook Form + Zod · Resend. The API client is generated from OpenAPI with Orval.
- **Delivery:** GitHub Actions builds Docker images and publishes them to GHCR. They are deployed to a VPS behind Caddy, and a one-shot migration step gates every release.
- **Quality:** Vitest, Testing Library, MSW, Playwright end-to-end tests, Sentry.

---

## Selected work

| Project | What it is | Stack |
|---|---|---|
| [Colendo](https://colendo.vercel.app) | Document collection and onboarding for UK accounting firms. Clients complete a no-login portal on their phone, uploads are checked by AI, and email, WhatsApp and SMS reminders chase automatically. | Turborepo · NestJS (Fastify) · Prisma · BullMQ · S3 · Next.js |
| [DevWorkspace](https://github.com/Ahad-dev/devworkspace) | Engineering workspace with projects, tasks, work-session handoffs and an end-to-end encrypted vault. Claude turns client messages into draft tasks. | Next.js · Supabase · Claude API · Playwright · axe |
| [Document Intelligence](https://github.com/Ahad-dev/document-intelligence) | Upload PDFs, images and DOCX files, run OCR on a GPU worker, then search with five modes, including semantic Q&A. | FastAPI · Next.js · EasyOCR · Qdrant · Jina embeddings · Supabase |
| [ProofLens](https://prooflens-ten.vercel.app) | Checks a used laptop or phone listing against the seller's screenshots. | Next.js · Gemma 4 (Google GenAI) · Zod |
| [FYPify](https://github.com/Ahad-dev/fypify) | Runs the university final-year-project lifecycle: supervisor assignment, committee evaluations and document submissions. | Spring Boot · Next.js · PostgreSQL · WebSockets |

Most product and client repositories are private, so the live links above are the best way to see the work.

---

## Websites for businesses

Custom-designed Next.js 16 sites with scroll-driven motion, reduced-motion fallbacks and static deployment on Vercel.

- [Saddam Burger](https://saddam-burger.vercel.app): a Lahore burger house since 1998. As you scroll, the hero burger comes apart into an annotated exploded view.
- [Baranh](https://baranh-pk.vercel.app): the cuisine of Old Lahore across three branches. The site is a walk through the Walled City's gates.
- [Ali Teiseen](https://ali-teiseen.vercel.app): a luxury salon and academy in Lahore, with a full service menu and WhatsApp booking.
- [Jabril McKee](https://jabril-website.vercel.app): a personal brand site for an entrepreneur and financial educator.

Concept and pitch work: [Cheezious](https://cheezious-phi.vercel.app) · [Aesthetics Place](https://aesthetics-place.vercel.app) · [Canary Dental](https://canary-dental.vercel.app) · [Roshni Dental Care](https://roshni-dental-care.vercel.app)

---

## Stack

- **Languages:** TypeScript, JavaScript, Python, SQL, PHP, Java, C#, C/C++
- **Frontend:** React, Next.js (App Router), Tailwind CSS, shadcn/ui + Radix, TanStack Query and Table, Zustand, React Hook Form + Zod, GSAP, Motion, Lenis
- **Backend:** Node.js, NestJS, Express, Fastify, FastAPI, Spring Boot, Laravel, REST + OpenAPI, Socket.io, BullMQ
- **Data:** PostgreSQL, Prisma, Redis, MongoDB, Supabase, Neon, Qdrant, S3-compatible storage
- **AI:** Claude API, Gemini and Gemma, LLM assistants and pipelines, embeddings and vector search, OCR, Langfuse
- **Delivery and quality:** Docker, GitHub Actions, GHCR, Caddy, Vercel, Sentry, OpenTelemetry, Prometheus, Jest, Vitest, Playwright, MSW, axe

---

## How I work

- **Spec first.** Larger projects start with a written spec, a build plan and a decision log. I also keep an honest record of what is built against what is specified.
- **Checks are part of the build.** Typechecking, linting, unit and end-to-end tests and accessibility checks run before anything ships.
- **Performance and accessibility are requirements.** Bundle budgets, Core Web Vitals checks, and responsive and reduced-motion paths are part of "done", not polish.

---

Open to freelance projects and collaboration. The fastest way to reach me is [email](mailto:muhammadahad211126@gmail.com) or [LinkedIn](https://www.linkedin.com/in/ahadmuzaffar/).
