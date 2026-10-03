# Room Scheduler

A full-stack meeting room booking and kiosk management system built with **Next.js 14**, **Prisma**, **PostgreSQL (Supabase)**, **NextAuth.js**, and **Google Calendar API**.

## Features

- **Room Discovery & Booking**: Browse conference rooms, inspect live availability, and reserve time slots (`/room/[roomId]`).
- **Kiosk Display Mode**: Dedicated tablet/wall-mounted room availability view (`/kiosk`).
- **Admin Controls**: Manage rooms, bookings, and employee access (`/admin/rooms`).
- **Google Calendar Sync & Email Notifications**: Calendar availability integration (`googleapis`) and transactional emails (`resend`).
- **Concurrency Safety**: Includes a concurrent booking verification script (`test-concurrent-booking.js`).

## Tech Stack

- **Frontend / API**: Next.js 14, React 18, TypeScript, Tailwind CSS
- **Database & Auth**: Prisma ORM, PostgreSQL (Supabase), NextAuth v4
- **Integrations**: Google Calendar API, Resend

## Prerequisites

- **Node.js** 18+ and **npm**
- A **PostgreSQL** database (e.g., Supabase)
- Google OAuth credentials (with `https://www.googleapis.com/auth/calendar.readonly` scope)

## Installation & Setup

```bash
# 1. Clone the repository
git clone https://github.com/Ali-HF/room-scheduler.git
cd room-scheduler

# 2. Install dependencies
npm install

# 3. Configure environment variables
cp .env.example .env.local
```

Fill in `.env.local` using `.env.example` as reference:

| Variable | Description |
| --- | --- |
| `DATABASE_URL` | Pooled PostgreSQL connection string (e.g., Supabase port `6543`) |
| `DIRECT_URL` | Direct PostgreSQL connection string for Prisma migrations (port `5432`) |
| `NEXTAUTH_URL` | Base URL (`http://localhost:3000` locally) |
| `NEXTAUTH_SECRET` | Random secret for NextAuth JWT/session signing |
| `ENCRYPTION_KEY` | 32-byte (64-hex-char) AES-256-GCM key for token encryption |
| `GOOGLE_CLIENT_ID` / `GOOGLE_CLIENT_SECRET` | Google OAuth client credentials |
| `NEXT_PUBLIC_SUPABASE_URL` / `NEXT_PUBLIC_SUPABASE_PUBLISHABLE_KEY` | Supabase project URL and public key |
| `ADMIN_EMAILS` | Comma-separated list of admin email addresses |
| `ALLOWED_EMAIL_DOMAIN` | Optional domain restriction (leave blank to allow all) |

```bash
# 4. Generate Prisma client, push schema, and seed employees
npx prisma generate
npx prisma db push
npm run seed

# 5. Start the development server
npm run dev
```

Open [http://localhost:3000](http://localhost:3000).

### Available Scripts

| Command | Description |
| --- | --- |
| `npm run dev` | Start Next.js development server |
| `npm run build` | Build production bundle |
| `npm start` | Start production server |
| `npm run lint` | Run ESLint |
| `npm run seed` | Seed employee records (`node seed-employees.js`) |
| `node test-concurrent-booking.js` | Test concurrent booking conflict handling |
