# FreeState Caregiver

Initial React/Vite + Node.js build for the FreeState caregiver platform.

## Included in this build

- React + Vite + TypeScript frontend
- Node.js + Express + TypeScript backend
- PostgreSQL/Prisma starter schema
- Responsive app shell
- **left rail** desktop navigation
- Mobile navigation
- Dashboard with:
  - **hero card** = Today's Plan
  - **progress** = Progress at a glance
  - **rx_card** = Prescriptions
  - hours_card
  - earnings_card
  - ai_card
- Warm FreeState background based on the supplied reference (`#F4ECE3`)
- Placeholder routes for the rest of the MVP
- Care Hours screen with clock-in/clock-out and manual-entry UI starter

## Run locally

Requires Node.js 20+.

### Frontend

```bash
cd client
npm install
npm run dev
```

Vite will start the frontend, usually at `http://localhost:5173`.

### Backend

In another terminal:

```bash
cd server
npm install
npm run dev
```

The API starts at `http://localhost:4000`.

### PostgreSQL / Prisma

Copy:

```bash
cp server/.env.example server/.env
```

Set `DATABASE_URL`, then:

```bash
cd server
npx prisma generate
npx prisma migrate dev --name init
```

## Naming conventions used in this project

- `left rail` — desktop vertical navigation
- `hero card` — Today's Plan
- `progress` — Progress at a glance
- `rx_card` — Prescriptions
- `hours_card` — Hours worked this week
- `earnings_card` — Estimated earnings
- `ai_card` — Ask FreeState AI
