# WebPerk 💻🛒
E-commerce platform for laptops, computers, and accessories.

## Stack
- Backend: Node.js + Express + TypeScript + Prisma + PostgreSQL
- Frontend: React + Vite + TypeScript + TailwindCSS
- Auth: JWT
- Payments: Stripe

## Setup

### Backend
```bash
cd backend
cp .env.example .env
npm install
npx prisma db push
npx ts-node prisma/seed.ts
npm run dev
```

### Frontend
```bash
cd frontend
cp .env.example .env
npm install
npm run dev
```
