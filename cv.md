# Mohammad Zaki Jariwala

**Location:** Seawoods, Navi Mumbai, Maharashtra, India (open to global relocation)
**Email:** jariwalazaki@gmail.com
**Phone:** +91 9601406034
**LinkedIn:** https://linkedin.com/in/zakijariwala
**GitHub:** https://github.com/zakijariwala

## Summary

Systems Engineer with 3 years running mission-critical banking infrastructure (99.999% uptime, 30,000+ users), now building toward AI Product Manager / technical product roles. Combines enterprise infrastructure depth (IDM, Linux/RHEL fleets, disaster recovery) with independent 0-to-1 product experience across AI automation pipelines, mobile, and JAMstack — 4+ shipped products, all self-directed, several at zero budget. AWS Certified Solutions Architect – Associate, Google GenAI Leader. Proven team leadership (5 engineers) and stakeholder communication, sharpened by running a technical interview-coaching practice for 50+ clients.

**Alternate framing (Platform/SRE):** Systems Engineer specializing in Identity & Access Management (IDM) and enterprise infrastructure operations within banking environments. Expert in infrastructure modernization, on-premise containerization, and high-availability systems (99.999%), expanding into Platform Engineering, SRE, and multi-cloud architecture.

**Alternate framing (AI Engineering/Automation):** Systems Engineer and automation architect specializing in end-to-end LLM orchestration, GenAI workflow design, and data pipeline engineering. Builds secure, high-performance automation frameworks using Python, multi-model API integration (Claude/Gemini), and headless distribution systems.

## Experience

### Tata Consultancy Services (TCS) — Deployed at State Bank of India (SBI GITC)
**Systems Engineer, IDM & Infrastructure** · 2023 — Present

- Led an operations team delivering 99.999% availability for Tier-1 banking applications across 30,000+ branch users: set team priorities, mentored 5 engineers, managed escalations end-to-end.
- Operated IBM Security Identity Manager (ISIM) on RHEL 8, managing user provisioning, access governance, and policy enforcement across 150+ application servers in an on-premise Tier-1 banking datacenter, maintaining 99.999% platform SLA via active-passive HA clustering and automated health monitoring.
- Drove infrastructure modernization: evaluated build-vs-buy tradeoffs, secured stakeholder alignment, led adoption of on-premise container-based workflows within RBI/SEBI compliance boundaries. Evaluated Podman vs Docker, defined container topology and orchestration approach, secured sign-off from security and compliance stakeholders. Translated engineering constraints into a prioritized delivery roadmap for leadership.
- Architected and executed Disaster Recovery runbooks in cross-functional coordination with application and database teams — IDM primary/replica switchover, application server restart sequences, database consistency validation — reducing Recovery Time Objective (RTO) from ~4 hours to under 2 hours (50% reduction) through structured tabletop drills and live execution.
- Automated recurring ops tasks (patch compliance checks, certificate rotation tracking, capacity utilization reports) in Python and Bash, eliminating ~8 hours/week of manual overhead across the team.
- Administered a multi-environment fleet of 150+ Linux (RHEL) and Windows servers: patch management, access governance workflows, incident response.

### Independent Coaching Practice
**Founder & Technical Communication Coach** · Oct 2025 — Feb 2026 (concluded)

- Founded and scaled a coaching practice from zero: client acquisition, curriculum design, and end-to-end delivery for 50+ engineering and management professionals.
- Designed a structured curriculum covering STAR-method framing, stakeholder communication, and senior-level interview strategy, iterating on client outcomes and session feedback.
- Developed repeatable frameworks for technical storytelling, enabling clients to translate complex engineering work into language accessible to non-technical decision-makers.

## Projects

### Zamaan Marine Digital Ecosystem (2025)
JAMstack storefront + B2B automation for a family business selling refurbished marine/industrial parts, at zero hosting cost.
- Identified the digital gap through direct conversations with 200+ B2B prospects, validating channels, value proposition, and pricing before writing code.
- Built an Astro JAMstack storefront with eBay Browse API integration (~60% reduction in per-SKU listing time vs. manual entry), hosted on Cloudflare Pages with GitHub Actions CI, zero recurring cost.
- Shipped an AI cold-email agent (Claude API prompt templates per industry vertical → Python orchestrator → Brevo SMTP with sender rotation/bounce handling) achieving 90%+ inbox delivery across campaign cycles.
- Instrumented full-funnel product analytics via PostHog (browse → click → eBay redirect), used to reprioritize listing categories and outreach targeting.
- Stack: Astro, Cloudflare Pages, GitHub Actions, Python, Claude API, Brevo, PostHog, eBay Browse API.

### Content Automation Pipeline (2025–2026)
LLM orchestration pipeline turning a YouTube transcript into a publication-ready content pack (2000+ word Medium article plus 5 social platform variants) in under 3 minutes.
- Designed and shipped a pipeline automating transcript ingestion, LLM transformation, and multi-platform output across 6 platforms, reducing time-to-draft by 85%.
- Built a "Failure First" quality-gate layer: heuristic validators detect hedging language, filler phrases, and passive-voice saturation; triggered gates resubmit with escalating specificity constraints until output clears all checks.
- Two-call Gemini 1.5 Flash architecture: Call 1 generates the full article (2000+ word floor enforced in prompt), Call 2 derives all 5 social variants from the finished article for cross-output coherence.
- 12 niche-specific prompt frameworks adapt tone/structure/framing per domain without modifying the core pipeline. Runs on GitHub Actions `workflow_dispatch`; CI-aware (eliminates blocking `input()` calls in the runner).
- Stack: Python, Gemini 1.5 Flash, google-generativeai, yt-dlp, GitHub Actions, atproto.

### Zamaan Automation (2026)
Data-driven SEO layer for the family eBay store, run as a formal experiment (null hypothesis, 90-day measurement window, explicit shutdown criteria written before the first blog post).
- Framed the experiment before building: null/alternative hypotheses, quantitative 90-day success threshold (50+ UTM-attributed eBay clicks/month), explicit shutdown criteria.
- Built the full SEO discovery layer: Astro 4 static site, automated daily eBay listing sync (OAuth client_credentials → paginated Browse API search), UTM-attributed CTAs across 6 product categories, Pagefind full-text search, PostHog analytics — total monthly cost £0.
- Shipped 5 SEO blog posts at launch to seed organic traffic ahead of the measurement window.
- Stack: Astro 4, TypeScript, Tailwind CSS, eBay Browse API, Pagefind, GitHub Actions, Cloudflare Pages, PostHog.

### run.to — Activity/Route-Generation PWA (2025)
Zero-build PWA generating closed-loop running routes to a precise target distance or time.
- Built a hexagonal geometric projection engine: computes a 6-sided polygon with random rotational offset, snaps waypoints to pedestrian paths via OSRM, iteratively adjusts radius until within tolerance of the target distance.
- Haversine fallback renders a "Simulation Mode" route when OSRM is unreachable, keeping the app usable without the API.
- Shipped as an installable, offline-capable PWA: two input modes (distance/time), per-km splits, GPX export for Garmin/Strava, Google Maps deep-link.
- Zero-build stack (Leaflet, Tailwind, Lucide via CDN — no npm/bundler); service worker caches the app shell.
- Stack: JavaScript, Leaflet, OSRM API, Tailwind CSS, Service Worker.

### Path of Supplication (2025)
Offline-first PWA delivering 22,000+ lines of multilingual Islamic liturgical content (Qur'an, Namaz, Dua, Ziyarat, A'maal) across 5 categories, sub-10ms search, 80MB offline payload, zero hosting cost.
- Structured 22,000+ liturgical records into an indexed export pipeline: 87MB authoring-side SQLite → Python export script → 2,704 JSON files + 4 index files, achieving sub-10ms client-side full-text search (Arabic/Urdu/English/Roman Urdu) with no query engine.
- Zero-build architecture (pure HTML/CSS/JS); service worker (v9) pre-caches the app shell and lazy-loads/persists the 80MB content payload via the Cache API.
- Ran a structured beta with 40+ testers across iOS Safari, Android Chrome, and desktop, triaging feedback across iterative service worker versions.
- Live: https://duas.zakijariwala.space · Stack: JavaScript, PWA, Service Workers, Python, SQLite.

### Ian Xiaohei Illustrations (2026, open source)
Open-source Claude Code skill for generating hand-drawn article illustrations across 9 culturally-grounded character variants and 4 image-generation providers.
- Ported a single-character, image-less Chinese-language Codex skill to English, added real multi-provider image generation, expanded to a 9-character system grounded in distinct art traditions (ukiyo-e, Madhubani, WPA poster, Arabic calligraphy, Adinkra/kente).
- Provider auto-detection (env var precedence: Gemini → OpenAI → Stability), stdlib-only for 3 of 4 providers, automatic DALL-E model fallback.
- Ran two rounds of structured multi-agent review (4 parallel review personas per round) before publishing; all findings resolved.
- GitHub: https://github.com/zakijariwala/ian-xiaohei-illustrations-english-claude-code · Stack: Python, Claude Code, Gemini 2.5 Flash, gpt-image-1, Imagen 3, Stability AI SD3.

### GidsTek Website Turnaround (2026)
Full Astro 6 replacement for an IT hardware reseller's WordPress site, delivered as a barter against a hardware purchase.
- Ran a full technical audit before quoting: 14.54s cold load, CLS of 1.0 (max possible), B-grade SSL, 5 missing security headers, stale WordPress demo pages still indexed by Google.
- Delivered a complete Astro 6/TypeScript replacement resolving all findings (sub-1s cold load, CLS 0, all 5 security headers added via `_headers`, legacy URL redirects preserved) — agency-equivalent value in Mumbai: ₹25,000–60,000, delivered as negotiation leverage rather than a paid engagement.
- Stack: Astro 6, TypeScript, Tailwind CSS, Cloudflare Pages, @fontsource/inter.

### ESP-Pocket Reader (2025)
Custom pocket-sized e-ink reading device.
- Architected a working hardware product end-to-end: ESP32-S3 microcontroller, 3.7-inch E-Paper display, embedded C++ firmware (ESP-IDF/PlatformIO) with SD card storage and SQLite content management — storing/paginating 50+ EPUB-converted documents in testing.
- Engineered a Python EPUB-to-SQLite ingestion pipeline, reducing per-book ingestion time to under 30 seconds for titles up to 500 pages.
- Stack: Embedded C++, ESP32-S3, ESP-IDF, PlatformIO, Python, SQLite.

### Personal Remote Dev Server (2024)
Persistent cloud Linux dev environment on Oracle Cloud Free Tier.
- Designed and maintained a fully persistent remote development environment with 99%+ uptime over 18+ months at zero recurring cost, enabling full-stack workflows from any device.
- Optimized for smartphone and laptop access via Zellij terminal multiplexing and Termius SSH, with automated session persistence eliminating context loss between work sessions.
- Stack: Oracle Cloud Free Tier, Zellij, Termius, Linux, Ubuntu.

## Education

**Bachelor of Technology (B.Tech), Electronics & Communication Engineering**
Dharmsinh Desai University · 2023

## Certifications

- **AWS Certified Solutions Architect – Associate (SAA-C03)** — completed 2024. Authored a 3-part Medium article series on the certification aimed at non-technical candidates.
- **Google GenAI Leader** (Google Cloud) — completed 2024. Applied GenAI product thinking, model evaluation, prompt design, and responsible AI leadership.
- **Professional Cloud Architect** (Google Cloud) — in progress, expected completion mid-2026.

## Skills

**AI Engineering & Automation:** LLM orchestration & GenAI workflow design, Anthropic Claude API & prompt engineering, AI agent design & deployment, Python AI pipelines/ETL, email marketing automation (Brevo, ZeroBounce, Hunter.io), AI product scoping & feasibility assessment, private AI security harnesses (familiar).

**Product & Leadership:** 0-to-1 product development, product discovery & requirements definition, cross-functional team leadership, technical storytelling & stakeholder communication, roadmapping & prioritization (familiar), user research & beta testing (familiar), STAR behavioral frameworks & coaching, French (learning).

**Development & Workflows:** Python (ETL/pipelines/scripting), JavaScript/TypeScript, Dart/Flutter, Astro JAMstack, Supabase & PostGIS, SQLite (embedded and pipeline storage), PostHog & product analytics, C++ embedded (familiar).

**Cloud & Platform Engineering:** Docker & containerization, GitHub Actions/CI-CD pipelines, AWS (Certified Solutions Architect), Cloudflare Pages & edge deployment, Oracle Cloud Free Tier, Google Cloud Platform (familiar), Infrastructure as Code (familiar).

**Infrastructure & Operations:** Linux (RHEL/Ubuntu), Identity & Access Management (IDM), disaster recovery & runbook automation, production incident management, high-availability systems (99.999% SLA), Windows Server, VMware/hypervisors.

**Hardware & Systems (familiar/learning):** ESP32-S3 microcontrollers, embedded C++/ESP-IDF/PlatformIO, E-paper display integration, hardware-software integration.
