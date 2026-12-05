# BioCool AI

> Your waste cools AI. AI's waste helps treat yours.

NYC sustainability hackathon: a conceptual two-liquid thermal exchange system linking liquid-cooled data centers and wastewater treatment plants, with a working offline software simulation.

## Run the demo

Open `index.html` in Chrome or another modern browser. No dependencies, API keys or server required. The file contains the simulation, user interface and rule-based alerts. [Demo instructions](docs/demo-guide.txt) · [Dashboard screenshot](docs/dashboard-preview.png)

## Visual process simulation

Use the **Live process simulation** tab (or open `simulation.html`) for an animated two-liquid process schematic, real-time modeled telemetry, energy balance checks and scripted 24-hour playback. Both views use the same sliders, scenarios and equations. Playback is a sequence of steady-state snapshots, not a transient plant model or trained AI. All files run offline.

## Locked quantitative case study

| Parameter | Nominal value |
|---|---:|
| Server heat | 5.00 MW thermal |
| Wastewater flow | 3 MGD |
| Wastewater supply temperature | 18 °C |
| Maximum example temperature rise | 9 °C |
| Heat transported | 4.95 MW thermal |
| Backup cooling | 0.05 MW thermal |
| Heat extracted at plant | 1.50 MW thermal |
| Heat pump electricity | 0.50 MW electrical |
| Useful digester heating | 2.00 MW thermal |
| Residual effluent heat | 3.45 MW thermal |

Hypothetical rounded results using the agreed simplified steady-state model. See [final team specification](docs/team-readme.md) for equations, assumptions, architecture, risks, roles and references. Heat recovered at the plant is part of the heat already transported by wastewater; do not double count it.

## Team collaboration

| Workstream | Suggested branch | Scope |
|---|---|---|
| Research & sustainability | `research` | Sources, baseline and impact |
| Hardware & systems | `hardware` | Architecture and physical interface |
| Software & AI | `software` | Simulation, alerts and demo |
| Product & pitch | `presentation` | Slides, narrative and submission |

See [CONTRIBUTING.md](CONTRIBUTING.md). Use pull requests into `main`; agree on changes to the locked case study before merging. The original notebook concept image referenced in the team specification was not supplied; a teammate can add it to `docs/diagrams/two-liquid-concept.png`.

## Status and limitations

Working physics-based simulation and rule-based control only. Predictive machine learning, fouling prediction, constrained optimization and physical sensor/PLC integration are proposed future work. No confirmed site partnership, physical prototype, validated field performance or net electricity, water or emissions savings are claimed.