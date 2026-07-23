# DROPLER — Dropshipping SaaS Dashboard

A SaaS concept dashboard for dropshipping operations with admin panels and revenue tracking.

**GitHub only — no live demo (in development)**

## What it is

A central dashboard for dropshipping owners and admins to manage products and track revenue. Built as a concept with role-based access control and PostgreSQL schema designed for multi-tenant analytics.

## Tech Stack

Next.js · TypeScript · Prisma · PostgreSQL

## Key Features

- Owner and admin roles with distinct dashboard access
- Google OAuth authentication (working in development)
- Revenue tracking and product management

## Setup

```bash
git clone https://github.com/sainttlaurel/DROPLER.git
cd DROPLER
npm install
cp .env.example .env.local
npx prisma migrate dev
npm run dev
```
