# hourswork

Time sheet for logging when you start and stop work each day, and seeing whether the month is ahead of or behind your daily target.

## Features

- Sign in with Clerk
- Daily target set on first access, such as 08:00
- Several start and stop times per day, checked to be in order
- Monthly table of weekdays with the total worked each day
- Color marker showing whether each day was above, at or below the target
- Balance for the month in the table footer

## Built with

- **App:** Next.js 14 (App Router, Route Handlers), React 18, TypeScript
- **UI:** Tailwind CSS, Radix UI, TanStack Table
- **Data and forms:** TanStack Query, Axios, React Hook Form, Zod, date-fns
- **Back end:** Clerk, Prisma, PostgreSQL

## Running locally

You need Node.js, pnpm, a PostgreSQL database and a [Clerk](https://clerk.com) application.

1. Clone the project and install the dependencies:

   ```bash
   git clone https://github.com/zagob/hourswork.git
   cd hourswork
   pnpm install
   ```

2. Create a `.env` file with your own values:

   ```env
   DATABASE_URL="postgresql://user:password@localhost:5432/hourswork"
   NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY=""
   CLERK_SECRET_KEY=""
   NEXT_PUBLIC_BASE_URL="http://localhost:3000"
   ```

3. Create the tables and run the app:

   ```bash
   pnpm prisma db push
   pnpm dev
   ```

   Use `db push` here: the files in `prisma/migrations` were generated for SQLite, which the project used at first.

Open http://localhost:3000.
