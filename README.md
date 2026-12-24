![devIQ Dentist](docs/banner.jpg)

# devIQ Dentist

A management system for dental clinics: patients, treatment, appointments and money in one place. Each clinic can have several branches. Arabic, right to left, built for touch screens.

**ديف آي كيو دينتست: نظام لإدارة عيادات الأسنان، من المواعيد وملف المريض لحد الأقساط والتقارير.**

**Live:** [product site](https://deviq-three.vercel.app) · [app](https://deviq-dentist.vercel.app)

> In active development. The source code is private; this page shows what the product does. The clinic in the screenshots is a fictional demo.

## Screens

| Product site | Online booking | Patient page |
|---|---|---|
| <img src="docs/site.jpg" width="480" alt="Product site"> | <img src="docs/booking.jpg" width="180" alt="Online booking page"> | <img src="docs/patient.jpg" width="180" alt="Patient page"> |

## Features

- **Clinical record:** cases, FDI tooth chart, diagnosis, treatment plans, visits, orthodontics, photos and X-rays
- **Daily work:** appointments, today's queue, follow-ups and reminders
- **Money:** payments, receipts, installments, expenses and branch comparison
- **For patients:** an online booking page, and a page to see the next appointment and balance
- **For the team:** permissions by role and branch, an audit log and Excel export

## Engineering

- Next.js 16 (App Router), React 19, TypeScript, Tailwind CSS 4, Supabase, Zod
- **Multi-tenant:** each clinic's data is kept apart by Postgres Row Level Security
- Database rules and access policies are covered by pgTAP tests, and the app logic by unit tests
