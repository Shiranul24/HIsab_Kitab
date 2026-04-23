# Billing Management MVP

## 1) Final architecture decision
- Stack: Next.js App Router + TypeScript + Tailwind + Supabase Postgres/Auth + Vercel.
- Why best for $0 MVP: one deploy target, free DB/auth, low DevOps, fast iteration.
- App is full-stack in one codebase with App Router pages and API routes.

## 2) Final folder structure
- `src/app`: pages + API routes
- `src/components`: shared UI and billing PDF button
- `src/lib`: auth, supabase clients, validation, billing calculations
- `supabase/schema.sql`: DB schema + RLS + analytical views
- `supabase/seed.sql`: starter data

## 3) Database ER model
- profiles 1:N products
- profiles 1:N bills
- bills 1:N bill_items
- products 1:N bill_items

## 4) Supabase schema / SQL models
- Use `supabase/schema.sql` in Supabase SQL editor.

## 5) Full API routes
- `POST /api/auth/register`
- `POST /api/auth/login`
- `GET /api/auth/logout`
- `GET|POST /api/products`
- `PUT|DELETE|POST /api/products/:id`
- `GET|POST /api/bills`
- `GET /api/bills/:id`
- `GET /api/admin/overview`

## 6) Authentication implementation
- Supabase email/password auth
- Role in `profiles.role` (`admin` | `salesman`)
- Route guards in `src/lib/auth.ts`
- Session enforcement in `src/proxy.ts`

## 7) Frontend pages/components
- Landing `/`
- Login/Register `/login`, `/register`
- Salesman Dashboard `/dashboard`
- Admin Dashboard `/admin`
- Product Management `/products`
- Billing `/billing/new`
- Bill History `/billing/history`
- Profile `/profile`
- Invoice detail `/billing/[id]`

## 8) Billing + GST calculation logic
- Centralized in `src/lib/billing.ts` (subtotal + GST + total with 2-decimal normalization).

## 9) PDF generation implementation
- `jspdf` + `jspdf-autotable` in `src/components/billing/download-button.tsx`.

## 10) Search/filter implementation
- Bill history supports date/user/product filters.
- Backed by `v_bill_search` view.

## 11) Security best practices
- Input validation via Zod
- Server-side role checks
- Supabase RLS policies
- Service role key used server-side only

## 12) .env example
- See `.env.example`.

## 13) Free deployment guide
### Supabase
1. Create free Supabase project.
2. Run `supabase/schema.sql`.
3. Configure auth email provider and copy keys.

### Vercel
1. Push repo to GitHub.
2. Import into Vercel free tier.
3. Add env vars from `.env.example`.
4. Deploy.

## 14) Seed data
- Run `supabase/seed.sql` after replacing profile IDs with real `auth.users` IDs.

## 15) MVP roadmap
- Inventory tracking
- Barcode scanning
- Multi-store support
- Thermal printer formats
- Payment collection and dues tracking

## Local run
```bash
npm install
cp .env.example .env.local
npm run dev
```
# HIsab_Kitab
