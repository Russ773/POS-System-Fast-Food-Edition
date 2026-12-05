<div align="center">

<img src=".github/readme/banner.png" alt="Fast Food POS: orders, kitchen display and admin" width="100%">

### A multi-location point of sale for fast food, in TypeScript from end to end.

A Node and Express API on PostgreSQL with real-time updates, a web admin console, a kitchen display, and a Windows POS
terminal that keeps taking orders when the network drops.

![TypeScript](https://img.shields.io/badge/TypeScript-5.6-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-20%2B-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-17-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)

![Express](https://img.shields.io/badge/Express-4-000000?style=flat-square&logo=express&logoColor=white)
![Socket.io](https://img.shields.io/badge/Socket.io-4-010101?style=flat-square&logo=socketdotio&logoColor=white)
![Prisma](https://img.shields.io/badge/Prisma-5-2D3748?style=flat-square&logo=prisma&logoColor=white)
![React](https://img.shields.io/badge/React-18-61DAFB?style=flat-square&logo=react&logoColor=black)
![Vite](https://img.shields.io/badge/Vite-5-646CFF?style=flat-square&logo=vite&logoColor=white)
![Electron](https://img.shields.io/badge/Electron-33-47848F?style=flat-square&logo=electron&logoColor=white)
![zod](https://img.shields.io/badge/zod-3-3E67B1?style=flat-square&logo=zod&logoColor=white)
![Status](https://img.shields.io/badge/status-in%20development-ff7a1a?style=flat-square)
![Licence](https://img.shields.io/badge/licence-MIT-555?style=flat-square)

</div>

---

## The pieces

| | App | What it does |
|---|---|---|
| 🧾 | **POS terminal** (`apps/pos-desktop`) | Electron and React. Order entry with modifiers, mock checkout, and an offline order queue |
| 👩‍🍳 | **Kitchen display** (`apps/kds-web`) | React. Live order tickets that move from open to ready as the kitchen works |
| 🛠️ | **Admin console** (`apps/admin-web`) | React. Menu, inventory, employees and shifts |
| ⚡ | **API** (`apps/server`) | Express REST API and a Socket.io gateway, with JWT sign-in for staff and PIN sign-in on paired devices |

Every location is separate from day one: `Organization → Location → (Employees, Menu, Inventory, Orders)`.

## How it fits together

```mermaid
flowchart LR
    pos["POS terminal<br>Electron"] -- "REST" --> api["API<br>Express + Socket.io"]
    admin["Admin console<br>React"] -- "REST" --> api
    api -- "Prisma" --> db[("PostgreSQL")]
    api -- "live updates,<br>one room per location" --> kds["Kitchen display<br>React"]
    api -- "live updates" --> pos
    kds -- "advance status" --> api
```

## An order's life

The POS creates orders; the kitchen display moves them on. Every change goes live to every screen paired with that
location.

```mermaid
stateDiagram-v2
    direction LR
    [*] --> OPEN: POS takes the order
    OPEN --> IN_PROGRESS: kitchen starts it
    IN_PROGRESS --> READY: kitchen finishes it
    READY --> COMPLETED: handed over
    OPEN --> CANCELLED
    IN_PROGRESS --> CANCELLED
```

## Keeps working offline

The terminal's Electron main process keeps a small JSON store (device pairing, the cached menu and a queue of pending
orders) in the app's `userData` folder. When the API cannot be reached, orders are queued with a client-generated
`clientRefId` and sent in order when the connection returns. The server de-duplicates on `clientRefId`, so a retry
never creates a second order.

```mermaid
sequenceDiagram
    participant T as POS terminal
    participant Q as Local queue
    participant A as API
    T->>A: create order
    A--xT: network down
    T->>Q: queue it with a clientRefId
    Note over T,Q: keeps taking orders
    Q->>A: send queued orders, in order
    A->>A: de-duplicate on clientRefId
    A-->>T: confirmed
```

> [!NOTE]
> The queue uses a JSON file rather than the originally planned `better-sqlite3`, to avoid native-module build
> tooling on Windows. The queue and retry rules are the same; swapping in SQLite later only touches
> `apps/pos-desktop/src/main/store.ts`.

---

## For developers

<details open>
<summary><b>Contents</b></summary>

- [Repository layout](#repository-layout)
- [Prerequisites](#prerequisites)
- [Setup](#setup)
- [Running](#running)
- [Roadmap](#roadmap)

</details>

### Repository layout

```
packages/
  shared/      shared TypeScript types, zod schemas and a typed API client
  db/          Prisma schema, migrations and seed (the source of truth for the data model)
  ui/          shared touch-friendly React components
apps/
  server/      Express REST API and Socket.io gateway (JWT and device/PIN sign-in)
  admin-web/   React (Vite): menu, inventory, employee and shift management
  kds-web/     React (Vite): live kitchen display, real-time order tickets
  pos-desktop/ Electron and React: order entry, offline order queue, mock checkout
```

### Prerequisites

- **Node.js** 20 or newer (developed on 24 LTS)
- **PostgreSQL** 17 on port 5432. `docker compose up -d` starts one from the included `docker-compose.yml`; a native
  install works just as well, as long as the connection string in `.env` matches.

### Setup

```bash
cp .env.example .env      # adjust DATABASE_URL and JWT_SECRET if needed
npm install               # every workspace
npm run db:generate
npm run db:migrate
npm run db:seed           # sample data, below
```

The seed creates:

| | |
|---|---|
| **Organisation** | Sample Burger Co., with the location Downtown |
| **Admin sign-in** | `admin@example.com` / `password123` |
| **Employee PIN** | `1234` (Alex Cook) |
| **Menu** | A Cheeseburger with a Size modifier, Fries, and one inventory item |

> [!CAUTION]
> These are sample credentials for local development only. Change `JWT_SECRET` and never seed a real deployment
> with them.

### Running

```bash
npm run dev                                 # API, admin console and kitchen display together

npm run dev --workspace=apps/server         # http://localhost:4000
npm run dev --workspace=apps/admin-web      # http://localhost:5173
npm run dev --workspace=apps/kds-web        # http://localhost:5174
npm run dev --workspace=apps/pos-desktop    # the Electron window
```

`npm run db:studio` opens Prisma Studio to look inside the database.

### Roadmap

- ✅ Multi-location data model, menu with modifiers, inventory, employees and shifts
- ✅ POS terminal with an offline queue, kitchen display, admin console
- ✅ Live updates per location over Socket.io
- ⬜ A real payment processor (payments are mocked today: cash or card recorded, no processor)
- ⬜ Automatic stock depletion and low-stock alerts
- ⬜ Reporting dashboards
- ⬜ Fine-grained role permissions
- ⬜ Receipt and kitchen printers
- ⬜ A signed Windows installer

<div align="center">
<br>
<sub>MIT licence. See <a href="LICENSE">LICENSE</a>.</sub>
</div>
