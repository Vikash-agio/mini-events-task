# Mini Event Manager – PyCray Assignment

This is a **client-side only Event Manager** built with the Next-Forge Turbo template (monorepo using Turborepo + pnpm).  
It uses **Next.js App Router, TypeScript, and TailwindCSS**.

---

## 📌 Features

- Add events with **Event Name** and **Date**
- View a list of added events
- Delete events from the list
- Built with **Next.js App Router** (no backend)
- **Client-side state management** using Zustand / useState
- Clean, mobile-friendly UI with TailwindCSS

---

## Tech
- Turborepo + pnpm (Next‑Forge Turbo template)
- Next.js (App Router) + TypeScript
- TailwindCSS (pre‑bundled)
- Zustand (state + localStorage persistence)

---

## 🚀 Setup & Run

Clone the repo and install dependencies:

```bash
git clone https://github.com/Vikash-agio/mini-events-task.git
cd pycray-pt
pnpm install

cd apps/web
pnpm dev

Local:   http://localhost:3001/events


pycray-mini-event-manager/
├── apps/
│   └── web/                 
│       ├── app/
│       │   ├── [locale]/
                 page.tsx     
│       │        └── events/      # Events page
│       │        └── page.tsx
│       └── components/
│           └── events/
│               ├── EventForm.tsx
│               └── EventList.tsx
├── packages/                
└── README.md


//Note
“Only the apps/web folder is committed due to size limitations. To run, place it inside a Next.js monorepo or run it standalone as a Next.js project.”


The apps/web folder contains the complete implementation of the /events page with all required features.

If you would like to review the full monorepo setup, I would be happy to walk you through it via a Google Meet screen share at your convenience. Please let me know a suitable time.
