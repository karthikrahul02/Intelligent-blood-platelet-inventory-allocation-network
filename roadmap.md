# Roadmap — 3D Live AI Blood Bank Command Center upgrade

## Done
- Inspect existing codebase (TanStack Start, React 19, dark theme already in place).

## In progress
- [ ] Complete this request: expand Simulation Lab controls and impact results; add AI Gateway platelet transfer planning; repair accessible navigation; verify all five requested pages.
- [ ] Verify simulation scenarios, AI recommendations, and transfer approval handoff end to end.
- [ ] Replace the dashboard background treatment with a more distinctive clinical palette.
- [ ] Add profile-based sign-in after the dashboard and AI workflow updates.
- [x] Install three / @react-three/fiber@^9 / @react-three/drei@^10 / @types/three
- [x] Central typed data model + seeded deterministic dataset (types, shelf-life rules, compatibility)
- [x] Central live simulation store (coherent ticks, alerts, transfer lifecycle, KPIs)
- [x] Rule-based AI allocation engine (labeled simulated)
- [x] Sidebar (12 items) + header (search, clock, connection, notifications, refresh)
- [x] Overview dashboard with dynamic KPIs + 3D blood-cell pulse card
- [x] 3D Hospital Network (nodes, routes, pulses, filters, detail panel, 2D fallback)
- [x] Blood Inventory + Platelet Inventory pages (table, filters, CRUD, validation, 3D bag in drawer)
- [x] Demand Forecasting page (7/14/30d, CI bands, demo baseline label)
- [x] Expiry Risk + Shortage Alerts pages (risk scores with explanations)
- [x] AI Allocation Engine page (recommendations -> approve -> transfer, route highlight)
- [x] Transfer Management page (statuses, approve/reject/advance, audit)
- [x] Analytics & Reports (utilization, wastage, CSV export)
- [x] Simulation Lab (scenario injection) + Settings
- [x] Route heads for all pages, verify in browser (Playwright), fix runtime errors
- [x] Security dependency floor update (bun add @tanstack/react-start@1.168.60 @tanstack/react-router@1.170.41 @tanstack/router-plugin@1.168.42 --minimum-release-age=0)
