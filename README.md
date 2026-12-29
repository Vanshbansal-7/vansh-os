# vansh-os

> A full-stack **personal operating system** built with **Next.js 16**, **React 19**, **TypeScript**, **Supabase**, and **Google Gemini AI** — uniting placement preparation, competitive exam tracking, YouTube workflows, focus timers, streaks, notes, documents, and an AI assistant in one dashboard.

**Live Demo:** [vansh-os-vlut.vercel.app](https://vansh-os-vlut.vercel.app)

---

## Screenshots

| Mission Control Dashboard | Exams Command Center | Universal Search |
| :---: | :---: | :---: |
| ![Dashboard](https://raw.githubusercontent.com/Vanshbansal-7/vansh-os/master/public/screenshots/03_dashboard_mission_control.png) | ![Exams](https://raw.githubusercontent.com/Vanshbansal-7/vansh-os/master/public/screenshots/exams_launcher_dashboard.png) | ![Search](https://raw.githubusercontent.com/Vanshbansal-7/vansh-os/master/public/screenshots/universal_search_palette.png) |

| Career & Placement | YouTube Tracker | Documents Vault |
| :---: | :---: | :---: |
| ![Placement](https://raw.githubusercontent.com/Vanshbansal-7/vansh-os/master/public/screenshots/placement_tracker_tab.png) | ![YouTube](https://raw.githubusercontent.com/Vanshbansal-7/vansh-os/master/public/screenshots/youtube_overview_fixed.png) | ![Documents](https://raw.githubusercontent.com/Vanshbansal-7/vansh-os/master/public/screenshots/documents_module_ui.png) |

---

## Project Overview

`vansh-os` is designed as a single personal workspace replacing scattered spreadsheets, note apps, and timers. It combines a layered Next.js App Router architecture (`components` → `services` → `repositories` → `datasources`), Supabase PostgreSQL storage with SQL migrations, and a Gemini AI assistant capable of tool-calling against live user data.

---

## Key Features

- **Mission Control Dashboard (`/`, `/mission`)** — Daily priorities, check-ins, focus timer/stopwatch, streak tracking, and daily Gita/quotes API.
- **Career & Placement (`/career`, `/companies`, `/modules/placement`)** — Subject/topic progress tracker and company ATS tracker.
- **Exams Command Center (`/modules/exams`, `/modules/cgl`)** — Dedicated trackers with dynamic `[slug]` exam routes.
- **YouTube Tracker (`/modules/youtube`)** — Overview, checklist tracker, and content vault.
- **Knowledge & Documents (`/documents`, `/resources`, `/learning`, `/projects`)** — TipTap rich-text notes, resource library, and documents vault.
- **Calendar, Timetable & Analytics (`/calendar`, `/analytics`, `/streak`)** — Unified daily timetable/timeline and Recharts progress charts.
- **Universal Search (`/api/v1/search`)** — Command-palette search across modules.
- **Gemini AI Assistant (`/api/v1/ai/chat`, `/api/v1/ai/intent`)** — Multi-key pool with failover, fast-path responses, OCR processing, and structured tool execution.
- **Supabase Auth (`/auth/callback`, `/auth/signout`)** — SSR session cookies via `@supabase/ssr`.

---

## Technology Stack

| Layer | Technologies |
| :--- | :--- |
| **Framework & Language** | Next.js 16.2.12, React 19.2.4, TypeScript 5 |
| **UI & Visualization** | Tailwind CSS 4, shadcn/ui, Framer Motion, Lucide React, Recharts |
| **Editor & State** | TipTap 3, Zustand, SWR, React Hook Form, Zod |
| **Backend & Database** | Supabase (`@supabase/supabase-js`, `@supabase/ssr`), PostgreSQL (`pg`) |
| **AI** | Google Gemini AI (`@google/genai`, `@google/generative-ai`) |
| **Testing & Tooling** | ESLint 9, Playwright, Vercel |

---

## System Architecture

```mermaid
flowchart LR
    U[User Browser] --> UI["Next.js App Router UI<br/>(React 19 + Tailwind + shadcn/ui)"]
    UI --> API["REST API Routes<br/>/api/v1/*"]
    API --> SVC["Services & Repositories<br/>(src/services, src/repositories)"]
    SVC --> DB[("Supabase PostgreSQL<br/>& Auth")]
    API --> AI["Gemini AI Engine<br/>(src/lib/ai/vansh-ai-engine.ts)"]
    AI --> TOOLS["Tool Declarations & Executor"]
    TOOLS --> DB
```

### AI Assistant Workflow

```mermaid
sequenceDiagram
    participant User
    participant API as /api/v1/ai/chat
    participant Engine as Gemini AI Engine
    participant Tools as Tool Executor
    participant DB as Supabase DB

    User->>API: Prompt / Query
    API->>Engine: Route with multi-key failover pool
    Engine->>Tools: Execute requested action (if needed)
    Tools->>DB: Read / update user records
    DB-->>Tools: Query result
    Tools-->>Engine: Structured context
    Engine-->>API: Response text
    API-->>User: Streamed / JSON reply
```

---

## Folder Structure

```text
vansh-os/
├── src/
│   ├── app/                  # App Router pages & /api/v1/* REST endpoints
│   ├── components/           # Feature modules, dashboard, layout, shadcn/ui
│   ├── datasources/          # Data source adapters
│   ├── hooks/                # Custom React hooks
│   ├── lib/                  # AI engine, Supabase SSR clients, Zod schemas, utils
│   ├── repositories/         # Data access repositories
│   ├── schemas/              # Validation schemas
│   ├── services/             # Business logic layer
│   ├── stores/               # Zustand state stores
│   └── types/                # TypeScript definitions
├── supabase/
│   └── migrations/           # 7 PostgreSQL schema migrations
├── docs/                     # Architecture, design system & product specs
├── scripts/                  # Asset & screenshot utility scripts
├── public/
│   ├── assets/               # App artwork & logos
│   └── screenshots/          # Captured UI screenshots
├── package.json
└── tsconfig.json
```

---

## Installation & Environment Configuration

1. **Clone the repository**
   ```bash
   git clone https://github.com/Vanshbansal-7/vansh-os.git
   cd vansh-os
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Create `.env.local` (never commit secrets)**
   Configure your Supabase project URL, anon key, server/service key (if used by server routes), and Gemini API key(s) in `.env.local`.

4. **Apply database migrations**
   Run the SQL files inside `supabase/migrations/` in order against your Supabase PostgreSQL instance.

5. **Run the app**
   ```bash
   npm run dev      # Development server at http://localhost:3000
   npm run build    # Production build
   npm run start    # Start production server
   npm run lint     # Lint codebase
   ```

---

## Important Implementation Details

- Default branch is **`master`**.
- AI integration uses `@google/genai` with a multi-key failover pool to handle quota limits gracefully.
- Additional product, database schema, and design documentation lives in [`docs/`](./docs/README.md).
- Secrets and `.env*` files are excluded via `.gitignore`.

---

## Project Status

**Active Development** — Core modules and live Vercel deployment are operational.

## Future Improvements

- Add `.env.example` template with documented environment variable names
- Add automated Playwright end-to-end test scripts in `package.json`
- Consolidate duplicate `main` branch when ready

## Author

- **Vansh Bansal** — [Portfolio](https://the-backstory-portfolio.vercel.app) | [GitHub](https://github.com/Vanshbansal-7) | [LinkedIn](https://www.linkedin.com/in/vansh-bansal0210)
