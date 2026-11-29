# MSNS-DEV® Learning & Revenue Management System (`lms-web`)

[![CI](https://github.com/H410M-H/lms-web/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/H410M-H/lms-web/actions/workflows/ci.yml) [![Release](https://img.shields.io/github/v/release/H410M-H/lms-web?include_prereleases&style=flat-square)](https://github.com/H410M-H/lms-web/releases) [![Discussions](https://img.shields.io/github/discussions/H410M-H/lms-web?style=flat-square)](https://github.com/H410M-H/lms-web/discussions)

Early T3 Stack web portal for **M. S. Naz High School** handling student registration with auto-generated IDs (`regAutoId`), class assignments, fee structures, and employee salary increments. (Evolved into production `H410M-H/msns-build`).

## 📸 Visual Preview (Live Production Evolution — `lms.msns.edu.pk`)

![MSNS LMS Portal](docs/screenshots/lms-production.png)

## 🗄️ Prisma Data Models

`users` · `sessions` · `classes` · `students` · `StudentClass` · `employees` · `fees` · `SalaryAssignment` · `SalaryIncrement`

## 🛠️ Tech Stack

- **Framework**: Next.js, React, TypeScript
- **API & ORM**: tRPC, Prisma ORM (`@auth/prisma-adapter`), PostgreSQL
- **Auth & UI**: NextAuth.js, Tailwind CSS, Radix UI, React Hook Form

## 🚀 Getting Started

```bash
git clone https://github.com/H410M-H/lms-web.git
cd lms-web
npm ci
cp .env.example .env    # DATABASE_URL, NEXTAUTH_URL, DISCORD_CLIENT_ID, DISCORD_CLIENT_SECRET
./start-database.sh
npx prisma db push
npm run dev
```
