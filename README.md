<div align="center">

<img src="./docs/banner.png" width="100%" alt="Ordin" />

# Ordin

**A multi-tenant ERP for textile businesses — stock, wholesale orders, and cutting, built module by module.**

[Features](#-features) · [Architecture](#-architecture) · [Getting Started](#-getting-started)

[![React](https://img.shields.io/badge/React-19-61DAFB?style=for-the-badge&logo=react&logoColor=black)](https://react.dev)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.7-3178C6?style=for-the-badge&logo=typescript&logoColor=white)](https://www.typescriptlang.org)
[![TanStack](https://img.shields.io/badge/TanStack-Router%20%7C%20Start%20%7C%20Query-FF4154?style=for-the-badge&logo=reactquery&logoColor=white)](https://tanstack.com)
[![Vite](https://img.shields.io/badge/Vite-6-646CFF?style=for-the-badge&logo=vite&logoColor=white)](https://vite.dev)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-4-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white)](https://tailwindcss.com)
[![Cloudflare Workers](https://img.shields.io/badge/Cloudflare_Workers-F38020?style=for-the-badge&logo=cloudflareworkers&logoColor=white)](https://workers.cloudflare.com)
[![License: MIT](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)](./LICENSE)

</div>

## About

Ordin is a multi-tenant ERP aimed at textile businesses — fabric wholesalers, stock rooms, and cutting floors. It models the real flow of the trade: fabric arrives as rolls with unique codes, orders place holds against available stock, approvals pin those holds to specific rolls, and the cutting floor consumes them roll by roll. Each tenant enables only the modules it needs, so a wholesaler and a retailer see different apps from the same codebase.

**Status:** Working front-end and domain model running entirely on mock/seed data through a repository abstraction layer. There is no real backend yet — the repository interfaces are deliberately designed so a real database and auth can be dropped in without touching the UI. Not production-ready.

## ✨ Features

- **Wholesale order punch:** Create and submit wholesale orders that place article-level stock holds, with optimistic-concurrency versioning and idempotent, request-id-keyed mutations.
- **Approvals with roll allocation:** Managers and owners pin each order line's hold to specific physical rolls, writing hold movements and advancing the order to `approved`.
- **Cutting floor:** Record cuts against allocated rolls, short-close lines that can't be fully cut, and swap a line's allocation between rolls — all version-checked and replay-safe.
- **Stock articles & rolls:** Manage articles with tenant-unique, normalised article numbers and rolls that carry sequential codes (e.g. `R-000001`) and an append-only movement history.
- **Stock inward:** Receive a supplier challan as one inward record plus one freshly coded roll per physical roll, idempotent on submit so a double-send never duplicates stock.
- **QR roll labels:** Generate printable PDF roll labels with embedded QR codes, and scan those codes in-browser to look up rolls on the floor.
- **Module gating:** Tenants enable `stock`, `wholesale`, and `retail` modules independently; navigation and screens filter through a single `hasModule` predicate, keyed off business type at signup.
- **Realtime sync hook:** A single `useRealtimeSync` hook bridges an event bus to TanStack Query cache invalidation, keeping open views (and other browser tabs, via `BroadcastChannel`) in sync.

<!-- TODO: Dashboard, Settings, Wholesale Challans, and the Retail module (Orders / Board / Due) are scaffolded as routes but currently render placeholders — document them as features once implemented. -->

## 🧱 Tech Stack

| Layer | Technology |
| --- | --- |
| Language | TypeScript 5.7 |
| UI | React 19 |
| Routing / SSR | TanStack Router, TanStack Start |
| Data fetching & cache | TanStack Query |
| Styling | Tailwind CSS 4 |
| UI primitives | class-variance-authority, clsx, tailwind-merge, lucide-react |
| QR & labels | qrcode, pdf-lib, @zxing/browser, @zxing/library |
| Build tooling | Vite 6 |
| Runtime / deploy target | Cloudflare Workers (Wrangler) |
| Package manager | Bun |

## 🏗 Architecture

Ordin is layered so the UI never depends on where data lives:

- **Domain (`src/domain`)** — framework-free TypeScript types and pure helpers: tenants, modules, users/roles, contacts, godowns, articles, rolls, inward, orders, holds, photos.
- **Repositories (`src/data`)** — interfaces describing every data operation (tenant-scoped reads/writes, optimistic-concurrency updates, idempotent stock mutations). `src/data/index.ts` binds the active implementation in one line. Today that's `mockRepositories`, which persists a single JSON database to `localStorage` and emits change events over a `BroadcastChannel` event bus.
- **Hooks (`src/hooks`)** — TanStack Query wrappers (`use-stock`, `use-orders`) plus `use-realtime-sync`, the only place screens observe data changes.
- **UI (`src/routes`, `src/components`)** — file-based routes and components that consume hooks and repositories through their abstractions, never the concrete store.

Swapping in a real backend means replacing the one binding in `src/data/index.ts` (and the event-bus implementation) with a database-backed set of repositories — no screen changes required.

```mermaid
flowchart LR
    R[Routes & Components<br/>src/routes · src/components] --> H[Hooks<br/>TanStack Query · useRealtimeSync]
    H --> I[Repository Interfaces<br/>src/data/repositories.ts]
    I --> M[Mock Repositories<br/>localStorage + BroadcastChannel]
    M --> S[Seed / Mock Data<br/>src/data/seed.ts]
    I -.-> B[(Real Backend<br/>database + auth)]

    classDef future stroke-dasharray: 5 5;
    class B future;
```

## 📁 Project Structure

```
src/
├── components/        # App shell, sidebar/topbar, UI primitives, feature dialogs
│   ├── stock/         # Roll cards, article picker/dialog
│   ├── ui/            # Button, input, dialog, sheet, select, badge, toaster
│   └── wholesale/     # Order form
├── config/            # Brand config and the module-gated nav registry
├── context/           # Session provider (active tenant + previewed role)
├── data/              # Repository interfaces, events, query keys, errors
│   ├── mock/          # localStorage-backed store + repositories
│   └── seed.ts        # Deterministic demo data (invented, no real names)
├── domain/            # Framework-free types & pure business logic
├── hooks/             # TanStack Query hooks + useRealtimeSync
├── lib/               # Orders, stock, permissions, labels, scanning, codes
├── routes/            # File-based routes (TanStack Router)
│   └── _app/          # Authenticated app shell: stock, wholesale, retail, …
├── router.tsx         # Router setup
└── server.ts          # Cloudflare Workers / TanStack Start server entry
```

## 🚀 Getting Started

### Prerequisites

- [Bun](https://bun.sh) <!-- TODO: pin a minimum Bun version if one is required -->

### Install

```bash
bun install
```

### Scripts

| Script | Command | What it does |
| --- | --- | --- |
| `dev` | `bun run dev` | Start the Vite dev server on port 3000 |
| `build` | `bun run build` | Build the app with Vite |
| `start` | `bun run start` | Run the built app locally with `wrangler dev` |
| `deploy` | `bun run deploy` | Deploy to Cloudflare Workers with `wrangler deploy` |
| `routes` | `bun run routes` | Regenerate the TanStack Router route tree (`tsr generate`) |
| `typecheck` | `bun run typecheck` | Type-check the project (`tsc --noEmit`) |

> **Note:** `wrangler.jsonc` and `src/server.ts` are present for deployment wiring only. This is a prototype running on mock data — it is not intended to be deployed as-is.

## 🗺 Roadmap

- [ ] Connect a real database backend behind the existing repository interfaces
- [ ] Add real multi-tenant authentication and authorization (replacing the previewed-role switcher)
- [ ] Implement the Retail module screens (Orders, Board, Due)
- [ ] Build out the Dashboard, Settings, and Wholesale Challans screens
- [ ] Replace the `BroadcastChannel` event bus with a server-pushed realtime transport

## 📄 License

MIT © 2026 Aditya Nandan — see [LICENSE](./LICENSE).

---

<div align="center">

Built by **Aditya Nandan**

[GitHub](https://github.com/adityanandancse) · [Portfolio](https://aditya.aditeraction.com) · [LinkedIn](https://www.linkedin.com/in/theadityanandan/)

</div>
