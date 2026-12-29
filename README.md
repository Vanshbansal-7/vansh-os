# vansh-os

A full-stack **personal operating system** built with **Next.js 16**, **React 19**, **TypeScript**, **Supabase**, and **Google Gemini AI**. It centralizes career/placement preparation, competitive exam tracking, YouTube content workflows, daily focus/streaks, notes, documents, and an AI assistant in one dashboard.

- **Live Deployment:** [vansh-os-vlut.vercel.app](https://vansh-os-vlut.vercel.app)

---

## Core Modules & Features

- **Mission Control Dashboard (`/mission`, `/`)** — Daily priorities, check-ins, focus timer/stopwatch, streak tracking, and daily Gita/quotes feed.
- **Career & Placement (`/career`, `/companies`, `/modules/placement`)** — Placement tracker, subject/topic progress, and company ATS tracker.
- **Exams Command Center (`/modules/exams`, `/modules/cgl`)** — Structured exam preparation trackers with dynamic `[slug]` modules.
- **YouTube Tracker (`/modules/youtube`)** — Overview, workflow tracker, and content vault.
- **Knowledge & Vault (`/documents`, `/resources`, `/learning`, `/projects`)** — Rich-text notes (TipTap), resources manager, and documents vault.
- **Calendar & Analytics (`/calendar`, `/analytics`, `/streak`)** — Unified timetable/timeline, scheduling, and Recharts-powered progress analytics.
- **Universal Search & AI Assistant (`/api/v1/search`, `/api/v1/ai/chat`)** — Fast command-palette search and Gemini AI assistant with multi-key failover, OCR processing, and tool calling.
- **Authentication (`/auth/callback`, `/auth/signout`)** — Powered by Supabase Auth & SSR cookies.

---


---

## Screenshots

| Mission Control Dashboard | Exams Command Center | Universal Search |
| :---: | :---: | :---: |
| ![Dashboard](https://raw.githubusercontent.com/Vanshbansal-7/vansh-os/master/public/screenshots/03_dashboard_mission_control.png) | ![Exams](https://raw.githubusercontent.com/Vanshbansal-7/vansh-os/master/public/screenshots/exams_launcher_dashboard.png) | ![Search](https://raw.githubusercontent.com/Vanshbansal-7/vansh-os/master/public/screenshots/universal_search_palette.png) |
---

## Tech Stack

| Layer | Technologies |
| :--- | :--- |
| **Framework** | Next.js 16.2, React 19.2, TypeScript 5 |
| **Styling & UI** | Tailwind CSS 4, shadcn/ui, Framer Motion, Lucide React, Recharts |
| **State & Data** | Zustand, SWR, React Hook Form, Zod, TipTap |
| **Database & Auth** | Supabase (`@supabase/supabase-js`, `@supabase/ssr`), PostgreSQL (`pg`) |
| **AI** | Google Gemini AI (`@google/genai`, `@google/generative-ai`) |
| **Tooling** | ESLint 9, Playwright, Vercel |

---

## Project Structure

```text
vansh-os/
├── src/
│   ├── app/             # Next.js App Router pages & /api/v1 REST endpoints
│   ├── components/      # UI, dashboard, layout, and feature module components
│   ├── datasources/     # Data access layer
│   ├── hooks/           # Custom React hooks
│   ├── lib/             # AI engine, Supabase clients, validation schemas, utils
│   ├── repositories/    # Repository layer
│   ├── services/        # Business logic services
│   ├── stores/          # Zustand stores
│   └── types/           # TypeScript types
├── supabase/
│   └── migrations/      # PostgreSQL SQL migrations
├── docs/                # Architecture, design system, and feature specs
├── scripts/             # Asset & screenshot utility scripts
└── public/              # Static assets and UI screenshots
```

---

## Getting Started

1. **Clone the repository**
   ```bash
   git clone https://github.com/Vanshbansal-7/vansh-os.git
   cd vansh-os
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Configure environment variables**
   Create a `.env.local` file with your Supabase project credentials and Gemini API key(s). Never commit `.env.local`.

4. **Apply database migrations**
   Run the SQL migrations in `supabase/migrations/` against your Supabase project.

5. **Run the development server**
   ```bash
   npm run dev
   ```
   Open [http://localhost:3000](http://localhost:3000).

---

## Scripts

```bash
npm run dev      # Start Next.js development server
npm run build    # Create production build
npm run start    # Start production server
npm run lint     # Run ESLint
```

---

## Documentation

Detailed architecture, database schema, design system, and feature specifications are available in the [`docs/`](./docs/README.md) directory.
