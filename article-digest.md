# Article Digest — Proof Points

Compact, source-grounded proof points for evaluations, cover letters, and outreach. Pulled from https://github.com/zakijariwala/resume (author's portfolio site data).

## Zamaan Marine Digital Ecosystem
- Validated demand via 200+ direct B2B prospect conversations before writing code.
- eBay Browse API automation: ~60% reduction in per-SKU listing time vs. manual entry.
- AI cold-email agent (Claude API + Brevo, sender rotation + bounce handling): 90%+ inbox delivery across campaign cycles.
- Full-funnel PostHog instrumentation on a fully static Astro/Cloudflare Pages frontend, zero recurring hosting cost.

## Content Automation Pipeline
- 85% reduction in time-to-draft: YouTube transcript to 2000+ word Medium article plus 5 social platform variants, in under 3 minutes.
- "Failure First" framework: heuristic validators (hedging language, filler phrases, passive-voice saturation) gate and force regeneration of generic LLM output.
- 12 niche-specific prompt frameworks without touching the core pipeline; runs on GitHub Actions `workflow_dispatch`, CI-aware to avoid blocking `input()` calls.

## Zamaan Automation
- Ran as a formal experiment: explicit null hypothesis, 90-day measurement window, quantitative success threshold (50+ UTM-attributed eBay clicks/month), shutdown criteria written before the first blog post.
- Full SEO discovery layer (Astro 4, daily automated eBay sync, Pagefind full-text search, PostHog) at £0/month.

## run.to
- Hexagonal geometric route-generation engine: iteratively converges on a target distance via OSRM snapping, with a Haversine "Simulation Mode" fallback when the API is unreachable.
- Zero-build, offline-capable installable PWA; 50+ alpha testers.

## Path of Supplication
- 22,000+ liturgical records restructured into an indexed export pipeline (87MB SQLite → 2,704 JSON files) achieving sub-10ms client-side multilingual full-text search.
- Offline-first PWA, 80MB content payload, zero hosting cost; 40+ testers across iOS/Android/desktop through a structured beta.
- Live: https://duas.zakijariwala.space

## Ian Xiaohei Illustrations (open source)
- Ported a single-character, image-less Chinese-language Codex skill to English; shipped real multi-provider image generation and a 9-character cultural variant system (ukiyo-e, Madhubani, WPA poster, Arabic calligraphy, Adinkra/kente).
- Passed two rounds of structured 4-agent review before publishing.
- GitHub: https://github.com/zakijariwala/ian-xiaohei-illustrations-english-claude-code

## GidsTek Website Turnaround
- Audit-driven rebuild: 14.54s cold load to sub-1s, CLS 1.0 to 0, added all 5 missing security headers.
- Delivered as negotiation leverage (barter for a hardware discount), not a paid engagement — agency-equivalent value ₹25,000–60,000 in Mumbai.

## ESP-Pocket Reader
- End-to-end hardware product: ESP32-S3 + E-Paper display, custom ESP-IDF/PlatformIO firmware, SQLite content storage.
- Python EPUB-to-SQLite pipeline: under 30 seconds per book for titles up to 500 pages.

## Personal Remote Dev Server
- Oracle Cloud Free Tier + Zellij + Termius: 99%+ uptime over 18+ months, zero recurring cost.

## TCS / SBI (day job) — quantified highlights
- 99.999% platform SLA across 150+ application servers (IBM Security Identity Manager on RHEL 8, active-passive HA clustering).
- RTO cut from ~4 hours to under 2 hours (50% reduction) via authored DR runbooks and structured drills.
- ~8 hours/week of manual ops overhead eliminated via Python/Bash automation (patch compliance, certificate rotation, capacity reporting).
- Leads 5 engineers; supports 30,000+ banking users.

## Certifications
- AWS Certified Solutions Architect – Associate (SAA-C03), 2024 — authored a 3-part Medium series aimed at non-technical candidates.
- Google GenAI Leader, 2024.
- Google Professional Cloud Architect — in progress, expected mid-2026.
