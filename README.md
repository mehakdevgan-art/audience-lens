# AudienceLens — AI-Powered Pre-Campaign Simulator

AudienceLens is an investor-grade, pre-campaign intelligence platform for the creator economy. It allows creators and brands to simulate audience reactions, calculate campaign ROI metrics, audit brand-creator alignment, run synthetic customer focus groups, analyze scriptWatch-retention line-by-line via heatmaps, and generate downloadable sponsorship valuation reports.

## Key Features

1. **Dual Entry Workspaces**: Explicitly tailored Creator Mode and Brand/Agency Mode.
2. **Hybrid Engine Integration**: Seamlessly switches between live OpenAI API + PostgreSQL (Supabase) connections and a sophisticated, context-aware Mock Sandbox fallback when credentials are absent. Perfect for instant clone-and-run evaluations!
3. **Audience Heatmaps**: Splice scripts line-by-line and overlay estimated WATCH retention scores alongside detailed inline feedback.
4. **Synthetic Focus Groups**: Watch 10 virtual customer personas debate, critique, and comment on your sponsorship proposal in a real-time scrolling forum chat.
5. **A/B/C Script Test Bench**: Bench script drafts side-by-side to determine which storytelling hooks optimize ROI.
6. **Negotiation Report PDFs**: Auto-compile campaign valuation benchmarks, reach charts, and demographics metrics into branded downloadable PDFs directly from your dashboard.

---

## Tech Stack & Architecture

- **Frontend**: Next.js 14 (App Router), React, TypeScript, Tailwind CSS, Recharts, Lucide Icons
- **Backend & Database**: Next.js API Routes, Prisma ORM, PostgreSQL (Supabase)
- **AI Simulation Pipeline**: OpenAI (GPT-4o-mini structured JSON modes)
- **Valuation Exporters**: html2canvas + jsPDF client compiling engines

---

## Getting Started

### 1. Installation

Clone this repository and install all dependencies:
```bash
npm install
```

### 2. Generate database clients

Ensure Prisma generated client instances exist for your typescript modules:
```bash
npx prisma generate
```

### 3. Run the Development Server

Start the local server immediately:
```bash
npm run dev
```
Open [http://localhost:3000](http://localhost:3000) in your browser. The application detects missing keys and initiates the **Mock Demo Sandbox**, allowing you to bypass logins and explore dashboards out-of-the-box!

---

## Environment Configuration

To link live services, copy `.env.example` into a `.env` file in the root folder:

```env
# Database connection for Supabase or local Postgres
DATABASE_URL="postgresql://postgres:password@localhost:5432/audiencelens?schema=public"

# OpenAI Access for simulations
OPENAI_API_KEY="sk-..."

# Supabase Client Authentication credentials
NEXT_PUBLIC_SUPABASE_URL="https://your-project.supabase.co"
NEXT_PUBLIC_SUPABASE_ANON_KEY="eyJhbG..."
```

---

## Project Structure

- `src/components/` - Shared UI elements (Navigation Sidebar, AI Focus Group threads, Audience Heatmaps)
- `src/app/` - App Router screens
  - `page.tsx` - Premium dark-theme Landing page with interactive engine layers
  - `auth/` - Authentication screens with instant bypass options
  - `role-selection/` - Workspace selectors
  - `creator/dashboard/` - Content testing optimizer, comment lists, rate calculators
  - `brand/dashboard/` - ROI forecasts, bot auditer, focus groups, A/B briefs
  - `pricing/` - Branded subscription tiers
  - `settings/` - Profile and API configuration
- `src/lib/` - Service wrappers
  - `openai.ts` - OpenAI structured prompt pipelines and mock fallback engines
  - `db.ts` - Safely instantiated Prisma clients
- `prisma/` - Database schemas
