## Izan Llorens Valero

**AI Implementation Engineer** — I take AI systems from the business problem to
production and own them once they are live. Valencia, Spain (CET).

For the past two years I have been the only technical person on my clients' projects:
scoping a problem nobody had written down properly, designing the system, building it,
and being accountable when it went live. That is the part I care about — the last mile,
not the demo.

**What that has looked like**

- LLM agents and assistants on the **Claude API**: tool use, **MCP** servers, and RAG
  over private knowledge bases, running against real business workloads.
- Integrations against **Shopify (GraphQL Admin API)**, Pinterest, Meta, Etsy and Google
  Search Console — OAuth flows, token lifecycles, and the failure modes that only show up
  in production: expired sessions, silently invalidated tokens, rate limits.
- A full brand migration on a live e-commerce store across two languages, with no
  downtime: 54 SEO titles, 436 image alt texts, 55 storefront translations and 286
  regenerated product images, verified in production.
- Production web infrastructure: locked-down CSP, an authenticated mail stack
  (SPF/DKIM/DMARC aligned and verified on an external receiver), bookings and payments
  with Next.js, Supabase and Redsys.

I also measure. On one project I A/B tested a review-request flow, found the hypothesis
did not hold, and recommended cancelling the paid plan it depended on — the bottleneck
was somewhere else. Knowing what *not* to build is part of the job.

**Stack** — Claude API · MCP · RAG · n8n · TypeScript · Python · Next.js · React ·
Supabase · Shopify (Liquid, GraphQL) · Vercel · Cloudflare

**Certified by Anthropic** — Building with the Claude API · Introduction to MCP ·
Claude Code 101 · Claude 101 · Introduction to Claude Cowork · AI Fluency (Framework &
Foundations, and for Builders)

---

📌 **[spam-score](https://github.com/izanllorensbach-dotcom/spam-score)** — layered spam
scoring for contact forms. No captcha, no third-party service, no stored data. Built
after a honeypot and a timing check let a bot straight through; sums weak signals instead
of deciding on one. Zero dependencies, 29 tests.

📌 **[watermark-scanner](https://github.com/izanllorensbach-dotcom/watermark-scanner)** —
finds and removes watermarks in video, images, PDF, DOCX and text, including the invisible
ones: zero-width characters, homoglyphs, Unicode tag characters and C2PA manifests. The hard
part is not crying wolf, so every check ships with its negative control (an emoji built
from ZWJ, genuinely Cyrillic text, a letterhead that repeats like a watermark). 27 checks,
no sample files to download.

*Most of my work lives in private client repositories. Happy to walk through any of it.*

📫 [LinkedIn](https://linkedin.com/in/izan-llorens) · izanllorensbach@gmail.com ·
Open to remote roles across the EU
