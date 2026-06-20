# EcoTrack AI - AI-Powered Sustainability Web Application

EcoTrack AI is a premium, futuristic, and highly interactive carbon footprint tracking, analytics, and gamified social application. It helps individuals understand, monitor, and reduce their daily carbon output through smart calculations, context-aware AI recommendations, daily eco-challenges, and verified offset purchases.

---

## 🚀 Key Features

1. **AI Carbon Calculator & Roadmap**: Calculates monthly carbon footprints (kg CO₂ equivalents) across transit, energy, food, shopping, water, and waste. Generates a personalized 12-month reduction roadmap.
2. **EcoBuddy AI Assistant**: A custom sustainable coach chatbot supporting browser-based Voice Synthesis and simulated Speech Recognition.
3. **Interactive Dashboard**: High-fidelity data visualizations (Line/Area trends and Category Bar charts) built on Recharts.
4. **Gamification System**: XP levels, streak rewards, and unique unlockable badges (e.g. *Zero Waste Hero*, *Transit Hero*, *Carbon Offseter*).
5. **QR Rewards Terminal**: Claim XP rewards instantly by simulating scans of public transit tickets, reusable mug exchanges, or plastic recycling bins.
6. **Travel Route Optimizer**: Side-by-side trip route analysis comparing emissions of gas sedans, hybrid cars, EVs, electric trains, and flights.
7. **Offset Marketplace**: Virtual credit shop to offset carbon footprints using earned XP gameplay points.
8. **Printable Sustainability Reports**: Certificate layouts with print-ready stylesheets (`@media print`) and seasonal habit predictions.
9. **Dark Mode & Light Mode support**: Smooth HSL color gradients matching glassmorphic backdrops.

---

## 🛠️ Tech Stack

* **Frontend**: Next.js 15, React 19, Tailwind CSS v4, Lucide React, Recharts, Framer Motion.
* **Backend**: Node.js, Express.js, Mongoose, Dotenv, Morgan.
* **Database**: MongoDB (with local JSON database fallback).
* **AI Integration**: Gemini / OpenAI APIs (with local AI Simulator fallback).

---

## 📁 Repository Structure

```
/
├── frontend/             # Next.js 15 React Application
│   ├── app/              # Routing pages (Landing, Dashboard, Calculator, etc.)
│   ├── components/       # Shared UI components (Navbar, GlassCard, EarthVisualizer)
│   ├── context/          # AppContext state manager & API connector
│   └── package.json      # Frontend package configuration
│
└── backend/              # Node.js Express server
    ├── data/             # Local database storage (db.json fallback)
    ├── db.js             # Database adapter (Mongoose & JSON failover)
    ├── models.js         # Mongoose schema definitions
    ├── routes.js         # Express endpoint handlers
    ├── aiService.js      # Gemini/OpenAI API caller & AI Simulator
    ├── server.js         # Express server entry point
    └── package.json      # Backend package configuration
```

---

## ⚙️ Quick Start Instructions

You can run this application immediately out-of-the-box. If no MongoDB database or Gemini API keys are configured, the server automatically Boots into **Simulation & Fallback Mode** (saving state locally to a JSON file and calculating carbon roadmaps via an intelligent rule engine).

### 1. Launch the Backend Server
```bash
# Navigate to the backend directory
cd backend

# Install dependencies
npm install

# Start the server (runs on http://localhost:5000)
npm start
```

### 2. Launch the Frontend Dev Server
```bash
# Navigate to the frontend directory
cd frontend

# Install dependencies
npm install

# Start development server (runs on http://localhost:3000)
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) in your browser to view the application.

---

## 🧪 Environmental Calculations Formula

Emissions are calculated using carbon coefficients based on EPA and IPCC guidelines:
* **Transportation**:
  * Gas Sedan: $\text{Miles} \times 0.404 \text{ kg CO}_2 \times 4.3 \text{ weeks}$
  * Hybrid Car: $\text{Miles} \times 0.242 \text{ kg CO}_2 \times 4.3 \text{ weeks}$
  * EV: $\text{Miles} \times 0.121 \text{ kg CO}_2 \times 4.3 \text{ weeks}$
* **Home Energy**:
  * Electricity: $\$ \text{ Bill} \times 1.2 \text{ kg CO}_2$ (decreased by 80% if Renewable matched)
  * Gas Heating: $\$ \text{ Bill} \times 2.0 \text{ kg CO}_2$
* **Diet & Food**:
  * Meat Heavy: $150 \text{ kg CO}_2\text{/month}$
  * Vegan: $25 \text{ kg CO}_2\text{/month}$
* **Water**:
  * Shower Length: $\text{Minutes} \times 0.15 \text{ kg CO}_2 \times 30 \text{ days}$ (decreased by 30% if low-flow aerators present)
* **Waste**:
  * Baseline: $40 \text{ kg CO}_2\text{/month}$ (decreased to $15 \text{ kg}$ if fully sorted & recycled)

---

## 🏆 Hackathon Gamification Mechanics

* **XP Threshold**: $\text{Level} \times 500 \text{ XP}$ is required to level up.
* **Level Progression**: Crossing a level boundary resets local level buffer XP, increments Level count, and awards a Graduate Badge.
* **Streak Boost**: Completing daily challenges increments active streak days. A 3-day streak awards $+10\%$ XP bonuses; a 7-day streak awards $+35\%$ XP bonuses.
