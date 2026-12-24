<p align="center">
  <img src="./assets/logo.svg" alt="FORGE CRM Logo" width="88" height="88" />
</p>

<h1 align="center">FORGE CRM</h1>

<p align="center">
  <strong>Run every membership. Track every rupee. Operate your gym from one disciplined system.</strong>
</p>

<p align="center">
  FORGE CRM is a full-stack multi-tenant Gym &amp; Fitness Studio Management CRM featuring a commercial onboarding site, Firebase Authentication (Identity Platform TOTP MFA ready), Cloud Firestore tenant isolation, INR partial-dues ledger, 7-day renewal queues, trainer rosters, and 1-tap front-desk attendance.
</p>

<p align="center">
  <a href="https://forge-crm-gym.vercel.app"><strong>Official Website</strong></a>
  &nbsp;&middot;&nbsp;
  <a href="https://forge-crm-gym.vercel.app/login?mode=signup"><strong>Create an Account</strong></a>
  &nbsp;&middot;&nbsp;
  <a href="https://github.com/PratyushRaj03/forge-crm-gym/releases/download/v2.0.0/forge-crm-gym-source-v2.0.0.zip"><strong>Download Source Code (v2.0.0)</strong></a>
  &nbsp;&middot;&nbsp;
  <a href="https://github.com/PratyushRaj03/forge-crm-gym/releases/tag/v2.0.0"><strong>Release Notes</strong></a>
</p>

---

## About the Project

**FORGE CRM** eliminates scattered WhatsApp reminders and spreadsheets for independent gyms, strength studios, and personal training teams:

- **Commercial Landing Site (`/`) & Direct Onboarding**: Visitors start on the official FORGE CRM site and can click **Create an Account** (`/login?mode=signup`) to provision an isolated Firebase gym workspace or launch the public demo directly.
- **Dashboard Command Center (`/dashboard`)**: Live KPI cards, Recharts revenue & membership distribution analytics, 7-day upcoming renewal queue, and recent activity feed.
- **Member Directory & Profiles (`/members`, `/members/[id]`)**: Auto-generated `FRG-...` IDs, lifecycle status filters (`Active`, `Expiring Soon`, `Expired`, `Suspended`), non-destructive renewals/plan upgrades, and full history preservation.
- **INR Billing Ledger & Partial Dues (`/payments`)**: Cash, UPI, Card, Bank Transfer, and Other payments with Paid/Partial/Pending/Refunded states, 1-click pending balance collection strip, printable receipts, and RBAC-gated CSV exports. *(Online Razorpay checkout is pre-wired as a v2 adapter.)*
- **Trainers & Front-Desk Attendance (`/trainers`, `/attendance`)**: Coach specializations and pay models (`Salary`, `Commission`, `Hybrid`), live floor headcount, 1-tap check-in/check-out, and duplicate same-day check-in prevention.
- **6-Role RBAC & Account Security (`/settings`)**: `Owner`, `Admin`, `Trainer` (assigned members only), `Receptionist`, `Accountant`, and `Viewer` permissions enforced across UI, Next.js API routes, and `firestore.rules`, plus progressive login cooldowns, session revocation, TOTP MFA, and immutable `auditLogs`.
- **Dark-First Workspace + Light Mode Toggle**: Default Dark UI (`#0B0D0F` / `#C6FF00`) with instant Light Mode toggle and an RBAC-aware right-click context menu.

---

## Technology Stack

- **Frontend & Framework**: Next.js 15.5 (App Router), React 19, TypeScript 6, Tailwind CSS v4 (landing page), Framer Motion, Lucide React, Recharts
- **Backend & Validation**: Next.js Server Route Handlers (`/api/*`), `firebase-admin`, Zod `.strict()` schemas
- **Database & Auth**: Cloud Firestore (`gyms/{gymId}/*`), Firebase Authentication + Identity Platform TOTP MFA
- **Hosting**: Vercel (zero-Docker serverless deployment)

---

## Download Source Code

Source files are distributed cleanly as a sanitized release archive with **no `.env.local`, private service-account keys, credentials, `.next`, or `node_modules`** included.

| Property | Value |
| --- | --- |
| **Archive** | `forge-crm-gym-source-v2.0.0.zip` |
| **Version** | `v2.0.0` |
| **Size** | `4.57 MB` (`4,790,573` bytes) |
| **Direct Download** | [Download forge-crm-gym-source-v2.0.0.zip](https://github.com/PratyushRaj03/forge-crm-gym/releases/download/v2.0.0/forge-crm-gym-source-v2.0.0.zip) |
| **SHA256** | `45b3f4efd87e102305ae9d41a8558cee66cb20560de78fde726fffc968fe6ebe` |

### Verify Checksum (Windows PowerShell)

```powershell
Get-FileHash .\forge-crm-gym-source-v2.0.0.zip -Algorithm SHA256
```

See [CHECKSUMS.txt](./CHECKSUMS.txt) and [CHANGELOG.md](./CHANGELOG.md) for verification details and release history.

---

## Quick Local Setup (After Extracting)

```bash
# 1. Install dependencies
npm install

# 2. Configure environment variables from .env.example
cp .env.example .env.local
#    Add your Firebase Web App & Admin SDK keys (or keep NEXT_PUBLIC_ENABLE_DEMO_MODE="true")

# 3. Deploy Firestore rules & indexes (optional for cloud workspaces)
firebase deploy --only firestore:rules,firestore:indexes

# 4. Run security checks & development server
npx tsx scripts/security-tests.ts
npm run dev
```

Open **`http://localhost:3000`** for the landing site, **`/login?mode=signup`** to create a gym workspace, or **`/login`** to launch **Development Demo Mode**.

---

## Live Application & Demo

- **Official Website**: **[https://forge-crm-gym.vercel.app](https://forge-crm-gym.vercel.app)**
- **Create Gym Account**: **[https://forge-crm-gym.vercel.app/login?mode=signup](https://forge-crm-gym.vercel.app/login?mode=signup)**
- **Instant Demo**: Open **`/login`** and click **Enter Demo Gym Dashboard** *(runs isolated in browser `localStorage` with 68 deterministic Indian member profiles — never modifies Firebase records)*.

---

## Security & Disclaimer

- No API keys, Firebase private keys, service-account JSON files, or `.env.local` secrets are published in this repository or release archive. Users configure their own credentials via `.env.local` copied from `.env.example`.
- Payment processing in v1 uses offline/manual INR ledger tracking; Razorpay, WhatsApp Business API, and transactional email are architectural placeholders until connected.

---

## Developer

**Pratyush Raj Srivastava**  
GitHub: [https://github.com/PratyushRaj03](https://github.com/PratyushRaj03)
