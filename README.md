AmbuWave Connect

AmbuWave Connect is an interactive web simulation for exploring how emergency vehicle priority at traffic signals could create a coordinated “green wave.” Compare a baseline ambulance trip with a priority-enabled run, inspect signal requests, and observe the modeled trade-offs for cross traffic.

> **Simulation only:** This project is a demonstrator. It does not connect to live ambulances, GPS, traffic signals, dispatch systems, or city traffic data. It must not be used to make real-world routing or signal-control decisions. Any time savings and traffic impact shown are outputs of the app’s simulation model, not validated operational results.

## What you can explore

- A real-time animated 3D road and traffic corridor.
- Preset illustrative corridors for Bengaluru, Mumbai, and New Delhi.
- Baseline and priority ambulance runs, with adjustable simulation speed and urgency.
- Signal phase changes and priority request status at intersections.
- Driver HUD, traffic-control room, split-screen, and protocol inspector views.
- Simulated network latency and packet loss, manual signal override, and construction detour behavior.
- Metrics such as ambulance trip time and red-light wait, cross-traffic delay, queue length, request acceptance, and fairness.
- Protocol message events displayed for learning and demonstration.

## Tech stack

- React 19 and TypeScript
- Vite 8
- Tailwind CSS 4
- Three.js for the 3D corridor
- Motion and Lucide React for interface animation and icons

## Run locally

### Requirements

- Node.js 20.19+ or 22.12+
- npm (a `bun.lock` file is also included if you use Bun)

### Install and start

```bash
git clone <your-repository-url>
cd <repository-folder>
npm install
npm run dev
```

Open the URL printed by Vite. The development script binds to port `3000` and listens on all network interfaces.

No API key or backend service is required by the current simulation. The repository includes an AI Studio `.env.example` template, but the simulation code does not currently use a Gemini API integration.

## Build and preview

```bash
npm run build
npm run preview
```

The production frontend is generated in `dist/`. The `preview` command serves the built app locally for review.

TypeScript check:

```bash
npm run lint
```

## How the simulation works

The simulation state and traffic-signal logic live in `src/simulation/engine.ts`. The app advances vehicles, ambulance progress, intersection signal phases, and priority request states over time. Scenario definitions and city road layouts are in `src/components/ScenarioSelector.tsx` and `src/simulation/cityPaths.ts`.

For an experiment, run a baseline and a priority scenario with the same settings, then compare the metrics in the dashboard. The result depends on the simulation’s assumptions and inputs; it does not establish that real-world deployment would produce the same outcome.

## Project structure

```text
src/
  components/       Simulation views, HUD, controls, metrics, protocol UI
  simulation/       Simulation engine, city layouts, audio helpers, tests
  types/            Shared TypeScript types
public/             Static assets and build-plan reference
index.html          Vite application entry page
vite.config.ts      Vite configuration
```

## Protocol and safety scope

The protocol inspector displays a simulated request/response exchange to help explain a possible emergency-priority interface. It is not an implemented, certified, interoperable traffic-control protocol. No requests are sent to physical infrastructure, and the displayed protocol should not be connected to real signal controllers without appropriate standards work, security review, authority approval, and safety validation.

## Contributing

Contributions are welcome. For changes to simulation behavior, include the assumptions being changed and update or add corresponding engine tests. Do not present simulated results as measured city performance or operational evidence.

## License

No license file is included in the project archive. Add a `LICENSE` file before publishing or accepting redistribution under an open-source license.
