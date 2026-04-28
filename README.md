# FinVault Hackathon Application

Participated in a hackathon hosted by Bank of America, bringing together students from across Ireland to work on a real world fintech application under timed conditions. Teams were tasked with identifying and fixing bugs, as well as implementing new features in FinVault, a work in progress personal finance and banking application. The challenges ranged from concurrency and database performance issues on the backend, to building fully functional frontend features from scratch. This repository contains Team Emerald's submission and my contributions for the event.

FinVault is a personal finance and banking application built with:

- **Frontend:** React, Tailwind CSS, Shadcn UI, Framer Motion, Recharts
- **Backend:** Node.js (Express), PostgreSQL, Drizzle ORM
- **Authentication:** JWT-based (stored in localStorage)
- **Database:** PostgreSQL (Neon)

---

## My Contributions — Samuel Rosiji

### 🐛 Bug 1 — Race Condition on Fund Transfer (`team/emerald/ch-01`)

**The Problem:**
The fund transfer route in `server/routes.ts` performed a "check-then-act" operation without proper database locking. The code checked the account balance, then waited via an intentional `setTimeout` delay of 8ms, then updated it — as three completely separate database operations. In that gap, a second transfer could come in simultaneously, read the same balance, pass the same check, and both transfers would go through even if there wasn't enough money for both — leaving the account overdrawn.

**The Fix:**
Placed the entire transfer operation inside a single database transaction using Drizzle ORM's `db.transaction()` method. This wraps the balance check, both account balance updates and both transaction records into one single uninterruptible operation. The database locks the account row for the duration so no concurrent transfer can interfere. The intentional `setTimeout` delay was also removed.

**Files Changed:**
- `server/routes.ts` — removed the buggy multi-step transfer logic, replaced with a single call to `storage.createTransfer()`
- `server/storage.ts` — added `createTransfer()` method using `db.transaction()`

**Tests:** `server/tests/bug1-race-condition.test.ts`

**Acceptance Criteria:**
- ✅ Two simultaneous transfers cannot both succeed if there are insufficient funds
- ✅ The intentional setTimeout delay has been removed
- ✅ Balance check and updates happen inside a single database transaction
- ✅ Insufficient funds returns a 400 error
- ✅ Both account balances update correctly on success

---

### 🚀 Feature 1 — Financial Analytics (`team/emerald/ch-04`)

**The Problem:**
The `/analytics` page was a complete stub showing only a "Coming Soon" message with no backend endpoint and no data being fetched or displayed.

**The Implementation:**
Created a new protected endpoint `GET /api/analytics/spending` that fetches all user transactions, groups the amounts by category and returns the totals as a clean JSON array. On the frontend, replaced the stub with a fully functional React component using Recharts PieChart. Each segment is colour coded by category, labelled with name and percentage, and shows the exact amount on hover. Handles the empty state gracefully with a friendly message when no data exists.

**Files Changed:**
- `server/routes.ts` — added `/api/analytics/spending` endpoint
- `client/src/pages/analytics.tsx` — replaced stub with full pie chart implementation

**Tests:** `server/tests/analytics.test.ts`

**Acceptance Criteria:**
- ✅ Backend endpoint returns spending grouped by category
- ✅ Analytics page displays a pie chart with real transaction data
- ✅ Each category shown with name and percentage of total spending
- ✅ Tooltip shows exact euro amount on hover
- ✅ Shows "No spending data yet" when no transactions exist
- ✅ Page is protected by JWT authentication
