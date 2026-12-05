Computer Science student at TU Berlin focusing on full-stack web/mobile applications, privacy-first static architectures, and local data/AI automation pipelines.

> Most of my active production and personal codebases are kept private to protect organizational media rights and personal data.

---

## Selected Projects

### [afghan-kultur.de](https://afghan-kultur.de) & [Sada-e-Naw](https://sada-e-naw.com) *(Production · Private Repo)*
Bilingual German (`LTR`) and Dari (`RTL`) web platform and media archive for *Afghanisches Kommunikations- und Kulturzentrum e.V.*
- **Stack:** Nuxt 4, Vue 3, TypeScript, Tailwind CSS, Nuxt Content v3, Sveltia CMS, Cloudflare Workers
- **Engineering Highlights:**
  - Dual-brand Nitro SSG pipeline deployed to shared Apache hosting with automated IPX WebP thumbnail prerendering and sitemap generation
  - Custom local-only Dev Studio featuring a Sharp media engine and YAML-safe bilingual content tooling
  - Zero-tracking, SSR-safe GDPR consent guard for third-party embeds and Single Source of Truth content schemas
  - Companion public OAuth worker: [`seardex/sveltia-cms-auth`](https://github.com/seardex/sveltia-cms-auth)

### Apple Health Analytics Dashboard *(Personal · Private Repo)*
High-performance local analytics dashboard built to ingest and interactively query 8.5M+ Apple Health XML records without browser bottlenecks.
- **Stack:** Python, DuckDB, SQLite, FastAPI, Vue 3, Vuetify, TradingView Lightweight Charts
- **Engineering Highlights:** Streaming XML ingestion into analytical DuckDB storage with low-latency FastAPI aggregation endpoints and interactive time-series visualization.

### Offline-First Language Learning App *(Android & Web · Private Repo)*
Cross-platform language learning application engineered for fully offline mobile and web use.
- **Stack:** Vue 3, Vuetify, Pinia, Capacitor, Dexie.js (IndexedDB), Python (spaCy, Ollama)
- **Engineering Highlights:** Client-side spaced-repetition engine backed by IndexedDB, interactive exercise modules, offline telemetry logging, in-app signed APK auto-updates, and a ~4,400-entry multilingual dictionary compiled via a local NLP/LLM data pipeline.

---

## Core Stack

| Area | Technologies |
| :--- | :--- |
| **Frontend & Mobile** | Vue 3, Nuxt 4, TypeScript, JavaScript, Tailwind CSS, Vuetify, Pinia, Capacitor, Dexie.js |
| **Backend & Data** | Python, FastAPI, Node.js / Nitro, DuckDB, SQLite, Cloudflare Workers |
| **Media, AI & Tooling** | Linux / WSL, Git, FFmpeg, Sharp, Whisper, Ollama, GitHub Actions / rsync |
