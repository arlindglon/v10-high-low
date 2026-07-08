# Roulette AI Predictor — Windows Setup Guide (Zero-Config)

## Prerequisites

1. **Node.js 18+** — Download from https://nodejs.org (includes `npm` + `npx`)
2. **Git** — Download from https://git-scm.com

> Bun is NOT required on Windows. Everything runs with plain `npm`.

## Installation (2 commands, that's it)

### Step 1: Clone the project
```powershell
git clone <repo-url>
cd <project-folder>
```

### Step 2: Install dependencies
```powershell
npm install
```
That's it. `npm install` automatically:
- creates `.env` with the right `DATABASE_URL` (via `postinstall` → `scripts/setup-env.mjs`)
- generates the Prisma client (`prisma generate`)

### Step 3: Start the dev server
```powershell
npm run dev:win
```
This single command:
1. ensures `.env` exists
2. runs `prisma generate`
3. runs `prisma db push` (creates `db/custom.db` with the schema)
4. pre-creates your per-instance DB (`db/custom-3001.db`)
5. starts Next.js on **port 3001**

### Step 4: Open browser
Go to `http://localhost:3001`

---

## Running on a different port

`npm run dev:win` defaults to **port 3001**. To use another port:

**PowerShell:**
```powershell
$env:PORT=3002; npm run dev:win
```

**CMD:**
```cmd
set PORT=3002 && npm run dev:win
```

Each port gets its own isolated database file (`db/custom-3002.db`), so running
multiple copies on different ports never mixes their data.

---

## Quick reference

| Command | What it does |
|---|---|
| `npm install` | Install deps + auto-create `.env` + generate Prisma client |
| `npm run dev:win` | Full setup + start Next.js on port 3001 (Windows) |
| `npm run db:setup` | Create `.env` + generate client + push schema (no server start) |
| `npm run db:push` | Push schema to the template DB (rarely needed manually) |
| `npm run db:generate` | Regenerate Prisma client |
| `npm run lint` | Run ESLint |

---

## What works on Windows (no changes needed)

- ✅ **Next.js 16** — fully cross-platform
- ✅ **TypeScript** — fully cross-platform
- ✅ **SQLite (Prisma)** — file-based, no server
- ✅ **XGBoost Engine** — pure TypeScript, no Python
- ✅ **Survivor X (83 models)** — runs in browser
- ✅ **All AI/ML** — in-process TypeScript
- ✅ **Tailwind CSS + shadcn/ui** — cross-platform
- ✅ **Per-instance isolation** — each port gets its own DB file

## How isolation works

Every running copy gets a unique **instance id** (= the port, unless overridden).
The instance id is used to name the SQLite file:

```
port 3001  →  db/custom-3001.db
port 3002  →  db/custom-3002.db
```

So history, learning data, AI memory, cache, statistics, predictions, and
sessions in one copy NEVER affect another copy. Deleting history in port 3001
only touches `custom-3001.db`.

To override the instance id explicitly (e.g. two copies on the same port but
different data — rare):
```powershell
$env:INSTANCE_ID="my-copy"; npm run dev:win
```

---

## Troubleshooting

### "Environment variable not found: DATABASE_URL"
This means `.env` is missing. Fix:
```powershell
npm run db:setup
```
or just re-run `npm install` (the `postinstall` script recreates `.env`).

### Port 3001 already in use
```powershell
# Find and kill the process
netstat -ano | findstr :3001
taskkill /PID <PID> /F
```
Or run on a different port: `$env:PORT=3002; npm run dev:win`

### Prisma client errors
```powershell
npm run db:generate
```

### Database schema out of sync
```powershell
npm run db:setup
```
This recreates the template DB with the latest schema. Your per-instance DB
is unaffected (it keeps its own data). To reset a per-instance DB, delete
`db/custom-<PORT>.db` and restart `npm run dev:win` — it will be recreated.

### Clean slate (delete everything)
```powershell
Remove-Item db\custom-*.db
npm run dev:win
```
