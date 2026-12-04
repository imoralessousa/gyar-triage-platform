# GYAR Operational Triage & Workforce Dispatch Platform

**2nd Place Award — I Reto OPPLUS (Cátedra OPPLUS – University of Málaga)**

A full-stack banking risk-triage, mathematical prioritization, and adaptive workload dispatch platform built with **Next.js 16 (App Router)**, **React 19**, **TypeScript**, and **Supabase (PostgreSQL)**. Developed collaboratively during the OPPLUS Banking Challenge, the system optimizes delinquent portfolio recovery across 39 agents and 12,000+ cases using a parametric scoring model ($F_2^*$), capacity-constrained allocation, and a cognitive fatigue-detection engine.

---

## Mathematical & Algorithmic Engine (`lib/`)

### 1. Parametric Risk-Scoring Function ($F_2^*$) — `lib/formula.ts`
Each pending case is scored by balancing expected recovery value and regulatory urgency against estimated handling effort:

$$F_2^*(x) = \frac{\ln(1 + D) \cdot P_{\text{rec}}(d) \cdot U_{\text{urg}}(d) \cdot P_{\text{bank}} \cdot C_{\text{cont}}(s)}{T_{\text{min}}(d) \cdot F_{\text{hist}}(f)} + \mathbb{I}_{\text{override} \land d > 90} \cdot 10^6$$

* **Logarithmic Debt Utility:** $\ln(1 + D)$ dampens extreme debt outliers ($D$ in EUR) while preserving monotonic priority.
* **Exponential Aging Urgency:** $U_{\text{urg}}(d) = 1 + 4 \exp\left(\frac{d - 60}{12}\right)$ accelerates priority as files approach the 90-day **IFRS 9 Stage 3** threshold.
* **Empirical Recovery & Contactability Curves:** Stepwise recovery probability $P_{\text{rec}}(d) \in \{0.80, 0.55, 0.35, 0.15\}$ and contact-state multipliers $C_{\text{cont}}(s) \in [0.3, 2.0]$.
* **Effort & Friction Denominator:** Normalized by expected handling duration $T_{\text{min}}(d) \in \{4.2, 5.8, 7.1, 9.3\}$ minutes and historical failed-attempt friction $F_{\text{hist}}(f) \in [1.0, 2.0]$.

### 2. Capacity-Constrained Workload Distribution — `lib/distribution.ts`
* **Regulatory Stage 3 Override:** When enabled, cases exceeding 90 days in arrears ($d > 90$) are guaranteed 100% coverage via round-robin assignment across active agents.
* **Greedy Load Balancing:** Remaining cases are sorted descending by $F_2^*$ and dispatched to the least-loaded agent without exceeding their daily shift capacity (`420` minutes).

### 3. Adaptive Cognitive Load Engine — `lib/cognitive.ts`
Evaluates each agent's rolling window of the last 3 closed cases to dynamically adapt their Next-Best-Action queue (`Top 10`):
* **`ALTA_TENSION` (Fatigue Alert):** Triggered when $\ge 2$ of the last 3 cases involved high-stress negotiations (payment promises or debt $> 50{,}000\text{ €}$); re-prioritizes the lowest-age file in the queue to reduce cognitive friction.
* **`ATASCADO` (Stall Recovery):** Triggered when $\ge 2$ recent attempts were unreachable (`estado_contacto = 6` or $\ge 3$ failed attempts); prioritizes scheduled callbacks (`estado_contacto = 4`) to restore momentum.
* **`NORMAL`:** Serves the highest $F_2^*$ case directly.

---

## System Architecture

```text
├── app/
│   ├── api/
│   │   ├── distribute/route.ts          # Paginated batch F2* scoring & Supabase upsert
│   │   ├── next-case/[agentId]/route.ts # Real-time queue & cognitive Next-Best-Action API
│   │   ├── close-case/route.ts          # Case resolution persistence & timestamping
│   │   ├── supervisor-data/route.ts     # Aggregated agent workload & SLA telemetry API
│   │   └── surge/route.ts               # Demand-spike simulation endpoint
│   ├── components/                      # Responsive Sidebar (39-agent search) & layout shell
│   ├── gestor/[id]/page.tsx             # Agent workspace with CIRBE/IFRS9 risk card & Top-10 queue
│   ├── supervisor/page.tsx              # Operations control tower (KPIs, bar chart & SLA donut)
│   └── page.tsx                         # Role-selection entry portal
├── lib/
│   ├── formula.ts                       # F2* mathematical scoring model
│   ├── distribution.ts                  # Multi-agent capacity-constrained allocator
│   ├── cognitive.ts                     # Behavioral state detector & queue re-ranker
│   ├── supabaseClient.ts                # Supabase client initialization
│   └── types.ts                         # Domain TypeScript interfaces
├── scripts/
│   └── seed_excel.ts                    # Chunked Excel-to-PostgreSQL ingestion pipeline
├── supabase/
│   └── schema.sql                       # Relational schema & composite performance indexes
├── tests/
│   └── hour1_sanity.ts                  # 12,000-case simulation verifying Stage 3 coverage & load balance
└── dataset_gyar.xlsx                    # Sample anonymized portfolio dataset
```

---

## Local Setup & Installation

1. **Clone the repository:**
   ```bash
   git clone [https://github.com/imoralessousa/gyar-triage-platform.git](https://github.com/imoralessousa/gyar-triage-platform.git)
   cd gyar-triage-platform
   ```

2. **Install dependencies:**
   ```bash
   npm install
   ```

3. **Configure environment variables:**
   ```bash
   cp .env.example .env.local
   # Fill in NEXT_PUBLIC_SUPABASE_URL and NEXT_PUBLIC_SUPABASE_ANON_KEY in .env.local
   ```

4. **Initialize PostgreSQL schema & seed data:**
   Run `supabase/schema.sql` in your Supabase SQL Editor, then populate the database from the Excel dataset:
   ```bash
   npx tsx scripts/seed_excel.ts
   ```

5. **Run the domain sanity check (optional):**
   ```bash
   npx tsx tests/hour1_sanity.ts
   ```

6. **Start the development server:**
   ```bash
   npm run dev
   ```
   Open `http://localhost:3000` in your browser.

---

## Tech Stack

* **Framework & UI:** Next.js 16 (App Router), React 19, TypeScript 5, Tailwind CSS 4
* **Database & Backend:** Supabase (PostgreSQL), Next.js Route Handlers
* **Tooling & Ingestion:** Node.js, `xlsx`, `tsx`