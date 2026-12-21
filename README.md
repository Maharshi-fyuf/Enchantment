# Enchantment

**A high-performance Personal Operating System designed to track heavy PPL lifting, arm wrestling protocols, and B.Tech cybersecurity study modules.**

Enchantment is engineered as a seamless, mobile-first web application featuring a cinematic "Heavenly" UI. It replaces disjointed tracking tools by centralizing rigorous physical training (Push/Pull/Legs) and academic progression (Cybersecurity and IT foundations) into a single, unified dashboard backed by a serverless cloud infrastructure.

---

## ⚡ Tech Stack

- **Framework:** React 19 & Vite
- **Language:** TypeScript
- **Styling:** Tailwind CSS v4
- **Animations & Physics:** Framer Motion
- **Database / Infrastructure:** Neon Serverless Postgres (`@neondatabase/serverless`)

---

## ✨ Core Features

* **Cinematic "Heavenly" UI:** Designed with a strict `bg-neutral-900` dark mode aesthetic, illuminated by "Cyber Green" accents. It utilizes translucent glassmorphic components, delicate `neutral-800` borders, and precise utilitarian typography.
* **Magnetic & Haptic Interactions:** Every button and card recoils smoothly on tap (`whileTap={{ scale: 0.98 }}`). On desktop, components feature spotlight hover effects—a radial gradient tracking the user's cursor across the grid.
* **Mobile-First Bottom Tabs:** On mobile breakpoints, the navigation effortlessly transitions into an iOS-style frosted glass bottom tab bar for ergonomic, thumb-driven use.
* **Framer Motion Gestures:** Seamlessly swipe cards left or right to execute quick actions (e.g., swiping a study module to mark it complete, or archiving a feed item).
* **Live DB Syncing:** Workout and study data is sent through the API to Neon Postgres, then loaded into the dashboard views.
* **Specialized Protocols:** Features custom data structures and interactive toggle widgets specifically designed for heavy Arm Wrestling routines (e.g., switching seamlessly between Hook and Riser training sets).

---

## 🚀 Local Setup Instructions

To run Enchantment locally, follow these steps:

### 1. Install Dependencies
Ensure you have Node.js installed, then install the required packages:
```bash
npm install
```

### 2. Environment Configuration
Copy [`.env.example`](./.env.example) to `.env` and set the server-only `DATABASE_URL` to your development Neon connection string. Do not prefix this secret with `VITE_` or commit `.env`.

### 3. Initialize the Database
Point `DATABASE_URL` at a fresh development database, then run:
```bash
npm run migrate  # create the workout and study tables
npm run seed     # add the exercise catalog and study days
```

### 4. Run the Dev Server
Start the Vite frontend and local API together:
```bash
npm run dev
```

Visit `http://localhost:5173` (or the port specified by Vite) to explore the dashboard.
