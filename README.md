# Platelet Pulse Network

Your Role: Frontend & UI/UX

Your main goal for Week 1 is:

Design and build the basic visual dashboard for your AI-based blood/platelet inventory allocation system.

You do not need to build the complete frontend perfectly this week. First create the design, structure, and a working dashboard skeleton.

✅ Task 1: Design 5 Dashboard Screens

You need to create wireframes/designs for these 5 screens:

1️⃣ Network Command Center (Main Dashboard)

This will be your home page.

Include cards showing:

 🏥 Total Hospitals

 🩸 Total Platelet Inventory

 ⏳ Units Nearing Expiry

 ⚠️ Hospitals at Shortage Risk

 🚨 Critical Alerts

Example layout:

-------------------------------------------------
| Sidebar | NETWORK COMMAND CENTER               |
|         |                                     |
| Dashboard | [10 Hospitals] [850 Units]        |
| Network   | [45 Near Expiry] [3 Shortage]     |
| Inventory |                                     |
| AI Console| -------- Charts --------          |
| Simulation|                                     |
|           | Critical Alerts                    |
-------------------------------------------------

This is specifically required as the first dashboard screen.

2️⃣ Hospital Network

Create a visual representation of hospitals.

For example:

       🏥 Hospital A
             |
          20 units
             ↓
🏥 Hospital C ←──── 🏥 Hospital B
       ↑
    Transfer

It should show:

 Hospitals as nodes

 Connections between hospitals

 Inventory movement

 Transfer direction

Later, you can use libraries like React Flow for this.

The Week 1 requirement is an interactive-style hospital network visualization concept.

3️⃣ Inventory Intelligence

This page should display:

 Hospital-wise inventory

 Platelet expiry status

 Demand

 Blood groups

Example:

HospitalInventoryDemandExpiry RiskHospital A12080🟢 StableHospital B3065🔴 CriticalHospital C7550🟠 Warning

This is your data monitoring page.

4️⃣ AI Allocation Console 🤖

This is one of the most important pages.

The user should be able to:

 Select forecast horizon

 Next 1 day

 Next 3 days

 Next 7 days

 Click:

[ Run Optimization ]

Then display transfer recommendations:

SOURCE        →     DESTINATION      UNITS
Hospital A    →     Hospital B       20
Hospital C    →     Hospital D       15

For Week 1, this can use mock data because the backend/AI model may not be ready yet.

5️⃣ Simulation Lab 🧪

Create controls to simulate:

 📈 Demand Spike

 🚨 Emergency Event

 🚚 Supply Delay

 🏥 Hospital Closure

Example:

SIMULATION LAB

Scenario:
[ Demand Spike ▼ ]

Affected Hospital:
[ Hospital B ▼ ]

Increase Demand:
[ +40% ]

[ RUN SIMULATION ]

This page allows users to test different situations.

🎨 Task 2: Create Your UI Design First

Before coding everything, you should first design the dashboard.

You can use:

Figma

 Stitch by Google (if available)

 Other AI UI design tools

But don't simply copy AI-generated designs. You need to decide the final layout, information hierarchy, navigation, dashboard density, and interactive cards.

My recommendation for you:

Use Figma for the final prototype.

Create:

 Login page (optional for Week 1)

 Main Dashboard

 Hospital Network

 Inventory Intelligence

 AI Allocation Console

 Simulation Lab

🎨 Task 3: Create a Design System

Before coding, decide the consistent UI style.

Your project can use this concept:

🔵 Primary Theme

Blue / Cyan

Represents:

 AI

 Healthcare technology

 Network intelligence

🚨 Risk Colors

StatusColor🔴 CriticalRed🟠 WarningOrange🟢 StableGreen🔵 Network IntelligenceBlue/Cyan

The document specifically requires consistent risk states and a design system covering colors, typography, spacing, cards, buttons, and charts.

💻 Task 4: Start the Frontend Project

You need to create the frontend using:

React

TypeScript

Vite

Tailwind CSS

The required structure is approximately:

frontend/
│
├── src/
│   ├── components/
│   ├── pages/
│   ├── layouts/
│   └── services/
│
├── package.json
└── README.md

Also create a basic navigation skeleton.

📁 Recommended Folder Structure for YOU

I suggest you structure it like this:

frontend/
│
├── src/
│   │
│   ├── components/
│   │   ├── Sidebar.tsx
│   │   ├── Header.tsx
│   │   ├── StatCard.tsx
│   │   ├── AlertCard.tsx
│   │   └── InventoryTable.tsx
│   │
│   ├── pages/
│   │   ├── Dashboard.tsx
│   │   ├── HospitalNetwork.tsx
│   │   ├── Inventory.tsx
│   │   ├── AIAllocation.tsx
│   │   └── SimulationLab.tsx
│   │
│   ├── layouts/
│   │   └── DashboardLayout.tsx
│   │
│   ├── services/
│   │   └── api.ts
│   │
│   ├── data/
│   │   └── mockData.ts
│   │
│   ├── App.tsx
│   └── main.tsx
│
└── package.json

This project was built with [Lovable](https://lovable.dev).

## Build with Lovable

Continue developing this project in the [Lovable editor](https://lovable.dev/projects/c328d7a9-7d69-4c3e-9016-253bf2cc76d3).

- **Ship faster**: describe what you want to build and Lovable handles the code.
- **Stay in sync**: every change made in Lovable is committed straight to this repository.
- **Full ownership**: this code is yours. Push to `main` on GitHub and your changes sync back into Lovable, ready for your next prompt.

## Development

Prefer working locally? You need Node.js and npm — [install with nvm](https://github.com/nvm-sh/nvm#installing-and-updating).

```sh
git clone <this-repository-url>
cd <repository-name>
npm i
npm run dev
```
