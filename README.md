# A Stoic Says - Next.js Stoicism Website with Daily AI News Reflections

A Stoic Says is a Next.js 16 web app for readers, students, and builders who want daily Stoic guidance grounded in real-world headlines.

It combines AI-generated article summaries, Stoic reflections, quote generation, and a searchable archive using React 19, TypeScript, Auth0, Vercel Postgres, and OpenAI.

## Live Demo
- Production: https://astoicsays.com

<!-- Use absolute production URLs for README images (https://...), not relative paths. -->
![A Stoic Says homepage preview](https://astoicsays.com/images/virtue.jpg)

## Why This Project Is Discoverable on GitHub
- Targets practical keywords users search for: Stoicism app, daily Stoic quotes, Next.js AI website, and Stoic reflections.
- Documents both learner value and developer implementation details in one README.
- Uses runnable setup commands and deployment steps for faster onboarding.
- Includes suggested GitHub topics aligned with framework, domain, and infrastructure.

## Table of Contents
- [Features](#features)
- [Tech Stack](#tech-stack)
- [Quick Start](#quick-start)
- [Project Structure](#project-structure)
- [Environment Variables](#environment-variables)
- [Architecture](#architecture)
- [Learning Modules](#learning-modules)
- [Deployment](#deployment)
- [SEO and Performance](#seo-and-performance)
- [Screenshots](#screenshots)
- [Use Cases](#use-cases)
- [Roadmap](#roadmap)
- [Contributing](#contributing)
- [FAQ](#faq)
- [Suggested GitHub Topics](#suggested-github-topics)
- [Links](#links)
- [License](#license)

## Features

### For Learners
- Read a daily Stoic dispatch that summarizes current opinion news with a philosophy-first lens.
- Browse historical entries and daily quote pages by date.
- Study Stoic philosopher profiles and guided Stoic Path learning chapters.
- Explore curated resources and practical pages (FAQ, about, terms, privacy, and contact).

### For Developers
- Uses Next.js App Router API routes for daily task automation, today lookup, archive, and entry retrieval.
- Includes source adapters and AI orchestration in isolated library modules for easier extension.
- Persists entries and quotes in Vercel Postgres with migration SQL scripts.
- Ships with Vercel cron configuration for scheduled daily generation.

## Tech Stack
- Frontend: Next.js 16 App Router, React 19, TypeScript, Tailwind CSS 4
- Runtime/Platform: Node.js + Vercel (serverless routes and cron)
- Analytics and Monitoring: Not configured in the repository by default
- Testing: ESLint-based static checks; no automated unit/integration test suite committed yet
- PWA: No service worker or PWA manifest configured in the current codebase

## Quick Start

### Prerequisites
- Node.js 20+ and npm
- Accounts/keys for OpenAI, Auth0, and a Postgres database (Vercel Postgres recommended)

### Install and Run
```bash
npm install --legacy-peer-deps
cp .env.local.example .env.local
npm run dev
```

Open http://localhost:3000

### Build and Validate
```bash
npm run lint
npm run build
```

## Project Structure
```text
.
├─ app/
│  ├─ api/
│  │  ├─ daily-task/route.ts
│  │  ├─ today/route.ts
│  │  ├─ archive/route.ts
│  │  ├─ entry/route.ts
│  │  └─ auth/[auth0]/route.ts
│  ├─ archive/
│  ├─ quotes/
│  ├─ stoics/
│  ├─ stoic-path/
│  ├─ resources/
│  ├─ layout.tsx
│  ├─ page.tsx
│  └─ sitemap.ts
├─ components/
├─ docs/
│  ├─ stoic-path/
│  └─ stoics/
├─ lib/
│  ├─ db.ts
│  ├─ source.ts
│  ├─ openai.ts
│  ├─ guardian.ts
│  ├─ stoic-path.ts
│  ├─ stoics.ts
│  └─ types.ts
├─ migrations/
├─ public/
│  └─ images/
├─ vercel.json
└─ package.json
```

## Environment Variables
Create a .env file in the project root:

```env
# Core app metadata
NEXT_PUBLIC_SITE_URL=http://localhost:3000

# Content source key used by lib/source.ts
SOURCE_API_KEY=

# Legacy/alternate naming seen in docs templates
GUARDIAN_API_KEY=

# AI generation
OPENAI_API_KEY=
OPENAI_MODEL=gpt-4o-mini

# Storage
POSTGRES_URL=

# Auth0
AUTH0_SECRET=
AUTH0_BASE_URL=http://localhost:3000
AUTH0_ISSUER_BASE_URL=https://YOUR-TENANT.us.auth0.com
AUTH0_CLIENT_ID=
AUTH0_CLIENT_SECRET=
AUTH0_AUDIENCE=
```

## Architecture
A Stoic Says follows a content pipeline architecture: fetch one current opinion article, generate structured Stoic outputs with OpenAI, persist to Postgres, then serve pages and APIs for web readers.

1. A scheduled cron or manual request calls the daily task endpoint.
2. The source layer fetches and normalizes the latest opinion article for a target date.
3. The AI layer generates summary, Stoic reflection, Stoic rewrite, tags, and quote-of-the-day data.
4. The data layer upserts entry/quote records into Postgres and handles archive queries.
5. App Router pages and API routes render daily and historical content with metadata and sitemap support.

```text
[Vercel Cron] --> [/api/daily-task]
                     |
                     v
             [lib/source.ts]
                     |
                     v
             [lib/openai.ts]
                     |
                     v
               [lib/db.ts]
                     |
     +---------------+----------------+
     |                                |
     v                                v
 [App Router Pages]            [API Endpoints]
```

## Learning Modules
- Stoic Path series covering practical topics like dichotomy of control, emotions, death, and voluntary hardship.
- Stoic philosopher profiles (Marcus Aurelius, Epictetus, Zeno, Cleanthes, Chrysippus, and more).
- Seneca-focused long-form reading module on happiness and virtue.
- Resource library pages connecting Stoicism learning to broader AI Sure Tech educational content.

## Deployment
Recommended deployment target: Vercel

```bash
npm run build
vercel --prod
```

Production URL:
- https://astoicsays.com

## SEO and Performance
- Uses Next.js metadata API for title, description, canonical, Open Graph, and Twitter cards.
- Includes schema.org JSON-LD for Organization and WebSite entities.
- Generates sitemap entries for static routes, archive pagination, quote pagination, and dated content.
- Uses optimized image delivery through Next Image and allowed remote image patterns.
- Maintains clean, keyword-relevant URL structure for archives, stoic profiles, and learning chapters.
- Supports daily content freshness through Vercel cron-driven generation.

## Screenshots
<!-- Use absolute production URLs for all screenshot images (https://...), not ./assets paths. -->

| Feature | Preview |
|--------|--------|
| Daily Stoic Dispatch Homepage | ![](https://astoicsays.com/images/stoic-country.jpg) |
| Seneca Learning Module | ![](https://astoicsays.com/images/seneca.png) |

## Use Cases
- Readers who want a daily Stoic interpretation of current events.
- Educators building modern philosophy learning experiences.
- Developers looking for a production-ready Next.js App Router AI content pipeline.
- Teams prototyping scheduled AI publishing workflows with Vercel and Postgres.

## Roadmap
- [ ] Add automated unit and integration testing for API routes and content pipeline logic.
- [ ] Introduce role-based protected dashboards with full Auth0 session workflows.
- [ ] Support multiple news source providers beyond the current opinion source adapter.
- [ ] Add richer archive filtering by Stoic tags, topic, and philosopher voice.

## Contributing
Contributions are welcome.

1. Fork the repository
2. Create a feature branch: git checkout -b feature/your-feature
3. Commit your changes
4. Push to your branch
5. Open a pull request

## FAQ

### What does A Stoic Says generate each day?
It fetches a current opinion article, creates an AI summary, generates a Stoic reflection and rewrite, and publishes a quote of the day for the same date.

### Is this project only a frontend website?
No. It includes App Router pages plus backend API routes and server-side library modules for content fetching, AI generation, scheduled tasks, and database persistence.

### Does this repository include production-ready authentication?
Auth0 integration scaffolding is present, but routes are currently public by default. You can extend it to enforce protected access where needed.

### How do I run the daily generation manually?
Start the app locally and call the endpoint directly, for example POST http://localhost:3000/api/daily-task, then verify results on the homepage or archive pages.

## Suggested GitHub Topics
Add these in repository settings for discoverability:
- stoicism
- nextjs
- typescript
- react
- openai
- vercel
- postgres
- app-router

## Links
- GitHub Organization: https://github.com/aisuretech/
- Website: https://astoicsays.com
- Contact: info@AISureTech.com

## License
No license file is currently committed (all rights reserved by default).
