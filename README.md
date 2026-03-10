# ARC Invoice

**Stablecoin invoicing for freelancers and businesses on ARC Network (Circle)**

Accept USDC and EURC payments with sub-second settlement, zero fee volatility, and automatic reconciliation.

---

## Features

- Create invoices with line items, tax, due dates
- Share payment links — clients pay in USDC or EURC
- Two roles: **owner** (full dashboard) and **client** (magic link, sees only their invoices)
- Export to CSV for QuickBooks / Xero / FreshBooks
- Powered by ARC Network — ≤350ms finality, dollar-denominated gas fees

## Tech Stack

- Vanilla React (no build step) — single `index.html` file
- Supabase — database + auth (magic links for clients)
- Vercel — hosting

## Deploy

1. Fork or clone this repo
2. Create a free project at [supabase.com](https://supabase.com)
3. Run the SQL from the setup screen to create the `invoices` table
4. Edit the three config lines in `index.html`:
```js
const SUPABASE_URL      = 'https://xxxx.supabase.co';
const SUPABASE_ANON_KEY = 'eyJhbGci...';
const OWNER_EMAIL       = 'you@example.com';
```
5. Push to GitHub → import to [vercel.com](https://vercel.com) → Deploy

## Built on ARC Network

ARC is Circle's Layer-1 blockchain purpose-built for stablecoin finance — predictable fees in USDC, deterministic sub-second finality, and opt-in privacy for sensitive payment data.
