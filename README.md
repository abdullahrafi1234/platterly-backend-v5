# Platterly — Backend

A full-stack food ordering platform backend built with Express, TypeScript, and Prisma.

## Live URL

Backend: <your-render-url>

## Features

- JWT authentication (httpOnly cookies)
- Role-based access (Customer, Provider, Admin)
- Meal CRUD with filters (category, price, search)
- Order management with status flow
- Reviews (order-verified)
- Admin panel (user management, order overview)
- Payment integration: SSLCommerz & Stripe

## Tech Stack

- Node.js, Express, TypeScript
- PostgreSQL, Prisma ORM
- JWT, Zod, bcrypt

## Setup

\`\`\`bash
npm install
npx prisma generate
npx prisma migrate dev
npm run dev
\`\`\`

## Environment Variables

\`\`\`
DATABASE_URL=
JWT_SECRET=
CLIENT_URL=
SERVER_URL=
SSLCOMMERZ_STORE_ID=
SSLCOMMERZ_STORE_PASSWORD=
SSLCOMMERZ_IS_LIVE=false
STRIPE_SECRET_KEY=
\`\`\`

## Admin Credentials

Email: admin@platterly.com
Password: admin123
