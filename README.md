# SkillSwap — Peer Skill Exchange & Time-Credit Platform

**Student:** Akshat (SOT) · **Roll Number:** `2601070047`  
**Live Deployment:** https://skillswap-peer-exchange-akshat-tech.vercel.app

A responsive web application where students teach what they know, learn what they need, and pay each other in time credits instead of money.

## Completed Features

### Core Modules
- **Skill Marketplace**: 15 pre-seeded peer skill offers with title, mentor, category, level (`Beginner`, `Intermediate`, `Advanced`), duration (`30` / `60` mins), credit cost (`1–5`), average rating, and live open slot counts. Supports combined search (title/mentor), category & level filters, sorting by credit cost or rating, `Fully Booked` lockouts, and self-booking prevention.
- **Credit Wallet & Ledger**: Every member starts with 10 credits. Balance is derived strictly from `startingCredits + sum(ledgerEntries)` so wallet balance and transaction ledger (`booking`, `refund`, `earning`) always reconcile.
- **Session Booking & Validation**: Enforces all 5 validation rules in one centralized engine (`src/engine/skillswap.ts`): sufficient credits, slot availability / future time check, max 3 active bookings per learner, overlapping session conflict detection, and no self-booking. Generates unique `BK-*` booking IDs and deducts credits immediately.
- **My Sessions**: Tracks learner bookings (`Booked`, `Completed`, `Cancelled`), enforces the real-time **2-hour cancellation refund rule** (100% refund `>= 2h` before start, 50% rounded down `< 2h` before start), reopens cancelled slots automatically, and allows a single 1–5 star rating per completed session.
- **Mentor Desk**: Validated offer creation (rejects empty titles, invalid credit costs, 0 slots, past slots, or overlapping slots), chronological bookings list sorted by start time, and `Mark Completed` enforcement (only after start time and never for cancelled sessions; credits reach the mentor only on completion).
- **Persistence & Demo Controls**: All state persists in `localStorage` across page refreshes, with a **Demo Member Switcher** and **Reset Demo** button.

### Optional Enhancements Included
- Category-based skill recommendations on the Marketplace
- 7-Day Calendar View toggle in My Sessions
- CSV Ledger export in Credit Wallet
- Top Mentors Leaderboard in Mentor Desk
- Light / Dark theme toggle

## Local Development & Verification

```bash
npm install
npm test        # Runs 13 unit tests covering all self-test scenarios
npm run build   # Type-checks and builds static bundle in dist/
npm run dev     # Starts local dev server
```

## Short Submission Note
- **Completed features**: All 5 required modules (Skill Marketplace, Credit Wallet, Session Booking, My Sessions, Mentor Desk), strict credit/ledger reconciliation, real-time 2-hour refund rule, all 5 booking guards, demo member switcher, `Reset Demo`, `localStorage` persistence, plus all 5 optional enhancements (category recommendations, 7-day calendar view, CSV ledger export, top mentors leaderboard, dark mode).
- **AI tools used**: Antigravity (Gemini 4 Hydrogen).
- **Known issues**: None observed; all data persists client-side in browser `localStorage` per browser profile.
