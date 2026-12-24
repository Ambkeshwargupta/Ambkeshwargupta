<div align="center">
  <img src="./assets/hero.svg?v=architectural-v4" alt="AG Engineering Lab — Ambkeshwar Gupta beside an original isometric computational architecture connecting AI, data science, software engineering and automation" width="100%" />
  <br /><br />
  <a href="https://ambkeshwargupta.github.io/Ambkeshwardigital/">EXPLORE PORTFOLIO ↗</a>
  &nbsp;&nbsp;·&nbsp;&nbsp;
  <a href="https://github.com/Ambkeshwargupta?tab=repositories">VIEW PROJECTS ↗</a>
  &nbsp;&nbsp;·&nbsp;&nbsp;
  <a href="https://studentbuilder.vercel.app/">STUDENTBUILDER ↗</a>
</div>

<br />

> **LEARN DEEPLY. BUILD DELIBERATELY. SHIP USEFUL TECHNOLOGY.**

## 01 / THE ENGINEER

I'm **Ambkeshwar Gupta**, a B.Tech student in **Artificial Intelligence & Data Science at Samrat Ashok Technological Institute (SATI), Vidisha, India**.

I enjoy understanding real-world problems and exploring how software, AI and data can be used to develop useful solutions. My engineering journey is about learning computer science, experimenting with emerging technologies and building practical digital products.

**Still learning. Constantly experimenting. Already building.**

| EDUCATION | CURRENTLY BUILDING | BASE |
|:---|:---|:---|
| B.Tech · AI & Data Science | StudentBuilder and practical software prototypes | SATI · Vidisha · India |

## 02 / THE CURRENT MISSION

<div align="center">
  <img src="./assets/engineering/learning-journey.svg" alt="Three parts of my engineering journey: learn computer science foundations, build practical products and explore emerging technologies." width="100%" />
</div>

I keep these three tracks moving together: strengthen fundamentals, turn learning into working software, and explore new ideas without pretending to have mastered them.

## 03 / SELECTED ENGINEERING BUILDS

Four projects. Four different problems. One continuous learning process.

### 001 — StudentBuilder
<div align="center">
  <a href="https://studentbuilder.vercel.app/"><img src="./assets/projects/studentbuilder.svg" alt="StudentBuilder — cyan opportunity discovery network connected to a human review pipeline." width="100%" /></a>
</div>

**Student Opportunity Intelligence Platform** · [Live platform](https://studentbuilder.vercel.app/) · [Source code](https://github.com/Ambkeshwargupta/Studentbuilder)

Student opportunities are scattered across institute pages, company announcements, feeds and event platforms. StudentBuilder brings discovery into one source-linked index.

**Engineering approach:** a Python discovery worker combines a curated source registry, RSS/Atom feeds, rotating search, bounded page extraction and AI-assisted structured extraction. Candidates enter a durable review queue. A separate verified-only public endpoint reads records that have been checked by a person against the organiser's original source.

**Built with:** Python · GitHub Actions · Vercel · Tavily / Exa · Firecrawl · Groq / OpenRouter

**Status:** Public platform with scheduled discovery and source monitoring. Automated discovery creates review leads — it does **not** automatically verify or publish them.

### 002 — FasalSathi
<div align="center">
  <a href="https://ambkeshwargupta.github.io/FASALSATHI/"><img src="./assets/projects/fasalsathi.svg" alt="FasalSathi — emerald illustration of a tomato leaf, field context and weather signals." width="100%" /></a>
</div>

**Tomato-focused Agricultural Assistance** · [Open prototype](https://ambkeshwargupta.github.io/FASALSATHI/) · [Source code](https://github.com/Ambkeshwargupta/FASALSATHI)

FasalSathi brings tomato photo assessments, local field records and weather-based disease-risk context into one lightweight application.

**Engineering approach:** a leaf-part preflight uses Pl@ntNet before the Supabase Edge Function can call Kindwise Crop.health for image assessment. Separately, Open-Meteo hourly weather feeds a local TOMCAST calculation for early blight, Septoria leaf spot and anthracnose. Supabase functions mediate scan and community-report requests.

**Built with:** JavaScript · Supabase Edge Functions · Pl@ntNet · Kindwise Crop.health · Open-Meteo · TOMCAST

**Status and limits:** Public GitHub Pages prototype. Live photo analysis depends on the configured Supabase backend and provider secret. The weather score estimates favourable conditions; it is not a disease probability. Humidity is a proxy for leaf wetness, not a field sensor. The external image model is not a model I claim to have trained.

### 003 — OfferShield
<div align="center">
  <a href="https://ambkeshwargupta.github.io/OfferShield/"><img src="./assets/projects/offershield.svg" alt="OfferShield — violet evidence shield linking company, recruiter, vacancy and offer information." width="100%" /></a>
</div>

**Recruitment & Offer Due-Diligence Platform** · [Open website](https://ambkeshwargupta.github.io/OfferShield/) · [Source code](https://github.com/Ambkeshwargupta/OfferShield)

Students can be asked to trust a company name, recruiter message or offer document without having enough context to check the details. OfferShield helps organise that evidence and identify what still needs independent confirmation.

**Engineering approach:** company-data discovery (including MCA open data), domain DNS and RDAP signals, original email-header parsing, document-aware review, structured company/recruiter/vacancy/offer comparisons and an ephemeral evidence graph. The optional backend uses Cloudflare Workers, D1 and Workers AI; a separate Node.js prototype is also included.

**Built with:** JavaScript · Node.js · Cloudflare Workers · D1 / R2 · Workers AI · data.gov.in

**Status and limits:** Public frontend with optional backend integrations. Some checks require owner-supplied credentials and Cloudflare resources. OfferShield is an investigation aid — **not** a fraud verdict, legal opinion, background check or guarantee that an offer is genuine. A company registration record does not prove recruiter authority.

### 004 — VayuGuard
<div align="center">
  <a href="https://ambkeshwargupta.github.io/SwachhVayu-AI/"><img src="./assets/projects/vayuguard.svg" alt="VayuGuard — blue environmental data instrument with wind-flow paths and pollutant trends." width="100%" /></a>
</div>

**City Air Desk · Environmental Information Prototype** · [Open prototype](https://ambkeshwargupta.github.io/SwachhVayu-AI/) · [Source code](https://github.com/Ambkeshwargupta/SwachhVayu-AI)

VayuGuard focuses on the gap between seeing an air-quality number and understanding what it can — and cannot — tell you about the day.

**Engineering approach:** Open-Meteo's CAMS Global model output powers the pollutant outlook and modelled U.S. AQI. The interface adds forecast context, saved places, local browser alerts, routine planning and a bilingual Air Guide backed by a Cloudflare Worker and Gemini.

**Built with:** JavaScript · Open-Meteo · Cloudflare Workers · Google Gemini · HTML / CSS

**Status and limits:** Public educational prototype. The dashboard shows **modelled U.S. AQI**, not CPCB National AQI or a nearby station measurement. The model grid is too coarse to represent exact street or indoor air conditions; lower forecast windows are relative comparisons, not safety guarantees.

## 04 / HOW I APPROACH ENGINEERING

<div align="center">
  <img src="./assets/engineering/approach.svg" alt="My product engineering approach: discover the problem, research evidence, prototype a useful version, then validate and improve it." width="100%" />
</div>

I want the work to be understandable as well as functional: what problem it addresses, which evidence it relies on, how the system is assembled and where its limits remain.

## 05 / TECHNOLOGIES IN MY PROJECTS

These are technologies I have used across the repositories above — not a claim of expertise in every tool.

| Area | Used in project work |
|---|---|
| **Programming & web** | Python, JavaScript, HTML, CSS, React, Vite, Node.js |
| **Cloud & application services** | GitHub Actions, Vercel, GitHub Pages, Cloudflare Workers, Cloudflare D1 / R2, Supabase Edge Functions |
| **AI, data & integrations** | Workers AI, Google Gemini, Kindwise Crop.health, Pl@ntNet, Open-Meteo, data.gov.in, Tavily, Exa, Firecrawl, Groq, OpenRouter |

**Currently studying:** C programming, computer science fundamentals, problem solving, data structures and algorithms, and AI / data science foundations.

**Exploring next:** machine learning foundations, deeper software engineering practices, cloud architecture and open-source collaboration.

## 06 / LEARNING IN PUBLIC

<div align="center">
  <img src="./assets/engineering/field-notes.svg" alt="Four engineering notes: discovery is not verification, crop photo inference differs from weather risk, evidence has boundaries, and modelled air data differs from CPCB station data." width="100%" />
</div>

A few principles emerging from the work:

- **Separate discovery from verification.** A search result is a lead, not proof.
- **Separate model outputs from product logic.** A weather-risk calculation and an image inference service answer different questions.
- **Keep evidence in context.** A consistent company name or domain does not prove who is authorised to make an offer.
- **Show data provenance.** A polished number is only useful when its source and limitations are visible.

## 07 / GITHUB ACTIVITY

My contribution calendar and public repositories are the activity record. I prefer the native GitHub signals over invented coding-hour totals, productivity scores or third-party counters.

[Explore all repositories →](https://github.com/Ambkeshwargupta?tab=repositories)

## 08 / CONNECT

Always curious about how things work. Always interested in building something useful. Open to meaningful collaborations, technical discussions, learning opportunities and interesting projects.

<div align="center">
  <a href="https://ambkeshwargupta.github.io/Ambkeshwardigital/">PORTFOLIO</a>
  &nbsp;&nbsp;·&nbsp;&nbsp;
  <a href="https://www.linkedin.com/in/ambkeshwargupta">LINKEDIN</a>
  &nbsp;&nbsp;·&nbsp;&nbsp;
  <a href="https://studentbuilder.vercel.app/">STUDENTBUILDER</a>
  &nbsp;&nbsp;·&nbsp;&nbsp;
  <a href="https://github.com/Ambkeshwargupta">GITHUB</a>
</div>

<div align="center">
  <br />
  <img src="./assets/branding/ag-mark.svg" alt="AG Engineering Lab monogram" width="78" />
  <br />
  <sub>AG // ENGINEERING LAB</sub>
  <br />
  **BUILD WITH PURPOSE · STAY CURIOUS · KEEP SHIPPING**
</div>
