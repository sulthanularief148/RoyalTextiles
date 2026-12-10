# BusyTextile AI — Textile Shop POS & Inventory (Royal Textiles)

A browser-based point-of-sale and inventory system for textile retailers, with GST billing, customer loyalty and a Google Gemini assistant that can identify fabrics from a photo. Built with React 19, TypeScript, Vite and IndexedDB.

> **Status:** working prototype. All data is stored locally in the browser, the dashboard figures are sample data and sign-in is a demo login — see [Limitations](#limitations).

## Overview

Textile shops sell by the metre, kilo, roll and piece, need HSN codes and GST on every bill, and rely on repeat customers. BusyTextile AI packs those workflows into a single-page app that runs entirely in the browser: products, sales, customers and shop settings are stored in IndexedDB through Dexie, so the app works without a backend and keeps its data between sessions.

## Key features

- **Point of sale** — product search by name or SKU, category filter, cart with per-line GST, customer lookup, Cash or Card checkout and auto-numbered invoices.
- **GST-ready receipts** — shop GSTIN, HSN code and tax rate per line, CGST/SGST split, discount line, print-optimised layout (`window.print()`), and one-tap sharing of the bill to the customer on WhatsApp.
- **Loyalty programme** — customers earn points on purchases and can redeem them at checkout; profiles show tier (e.g. Silver, Gold) and points balance.
- **Inventory** — add and edit products with type (fabric, yarn, accessory, ready-made), material, colour, variant, unit of measure (metres, kg, pieces, box, roll), HSN code, tax rate, price, cost price, supplier and minimum stock level; low-stock items are flagged.
- **AI assistant (Google Gemini)**
  - *Chat* — "BusyBot", a shop assistant for inventory advice, fabric knowledge and business questions, with conversation history.
  - *Image analysis* — upload a fabric photo and Gemini suggests the material, pattern, colour, a product name and a description for the catalogue.
- **Dashboard** — revenue, orders, customers and growth cards with line and bar charts (Recharts).
- **Shop settings** — shop name, GSTIN and other details used on receipts.
- **Local persistence** — Dexie (IndexedDB) with automatic seeding of sample products on first run.

## Tech stack

| Layer | Technology |
| --- | --- |
| UI | React 19, TypeScript 5.8 |
| Build tool | Vite 6 |
| Styling | Tailwind CSS (CDN), Inter font |
| Charts | Recharts |
| Icons | lucide-react |
| Local database | Dexie 4 (IndexedDB), `dexie-react-hooks` |
| AI | Google Gemini via `@google/genai` |

## Project structure

```
App.tsx                 Layout, sign-in gate and view switching
index.tsx               Entry point
types.ts                Product, Sale, Customer, ShopSettings and cart types
components/
├── POS.tsx             Billing, GST maths, loyalty redemption, receipt, print and WhatsApp share
├── Inventory.tsx       Product catalogue with add/edit and low-stock flags
├── Customers.tsx       Customer profiles, tiers and loyalty points
├── AIHub.tsx           Gemini chat and fabric image analysis
├── Dashboard.tsx       KPI cards and charts
├── Settings.tsx        Shop details (name, GSTIN…)
└── Sidebar.tsx, Login.tsx, Toast.tsx
services/
├── db.ts               Dexie schema (products, sales, customers, settings) and seed data
├── geminiService.ts    Gemini chat and multimodal image analysis
└── mockData.ts         Sample data
```

## Getting started

### Prerequisites

- Node.js 20+ and npm
- A Gemini API key from Google AI Studio (only needed for the AI assistant)

### Install and run

```bash
git clone https://github.com/sulthanularief148/RoyalTextiles.git
cd RoyalTextiles
npm install
```

Create `.env.local` in the project root:

```bash
GEMINI_API_KEY=your_gemini_api_key
```

Then start the dev server:

```bash
npm run dev
```

The app runs on http://localhost:3000. Sign in with the demo credentials defined in `components/Login.tsx`.

## Available scripts

| Script | Command | Description |
| --- | --- | --- |
| `dev` | `vite` | Start the dev server on port 3000 |
| `build` | `vite build` | Production build into `dist/` |
| `preview` | `vite preview` | Preview the production build |

## Limitations

This is a front-end prototype, so before using it in a real shop:

- **Data lives in one browser.** IndexedDB is per device and per browser profile; there is no sync, multi-user access or server backup.
- **Demo sign-in.** Authentication is a hard-coded client-side check, not real user management.
- **Sample dashboard.** KPI cards and charts use static sample figures rather than recorded sales.
- **API key exposure.** `vite.config.ts` injects `GEMINI_API_KEY` into the client bundle, so a deployed build would expose the key. For production, move Gemini calls behind a small server or serverless function.

---

Built by Sulthanul Arief — WebFarm Technovate (https://webfarmtech.com) · https://arief.pro
