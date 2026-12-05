# BioCool AI — hardware and systems engineering

**Owner:** Person 2 (hardware). **Status:** conceptual design, not procurement or field validation. The existing [team specification](team-readme.md) remains authoritative for the locked demonstration case. Newtown Creek is a candidate for study, not a confirmed partner.

## 1. Architecture

![Two-liquid thermal system and temperature control](diagrams/two-liquid-system.svg)

The treated effluent is an external coolant and thermal transport medium, not GPU-grade coolant. Heat crosses metal walls; fluids do not mix. Warm treated effluent returns to the plant's dedicated recovery station, not the raw sewage inlet. Organic sludge, not heat, provides the chemical energy for biogas.

```mermaid
flowchart LR
  P[Plant treated effluent] --> F[Automatic filter]
  F --> M[VFD pump and supply temperature sensor]
  M --> HX[Wastewater side of heat exchanger]
  HX -->|Warm effluent return| HP[Water-source heat pump]
  HP --> R[Residual heat management]
  R --> O[Permitted discharge or reuse]
  R -.->|Only after temperature and quality checks| M
  G[GPU cold plates] -->|Hot clean coolant| C[CDU / clean side of exchanger]
  C --> B[Independent backup cooling]
  B -->|Cooled clean coolant| G
  C -.->|Heat only| HX
  E[Electricity] --> HP
  HP -->|Separate heating-water circuit| D[Digester heating]
  S[Organic sludge] --> D
  D --> GAS[Biogas for existing utilization]
```

For a commercial facility, a clean facility-water loop may additionally isolate the wastewater exchanger from the rack CDUs. This adds a temperature approach and must be included in detailed sizing. The demo uses the simplified two-liquid interface.

## 2. Industrial equipment selection

Examples are candidate product families, not validated selections or quotations. Confirm water chemistry, materials, capacity, pressure, certification and redundancy with vendors.

| Equipment | Location | Practical specification / candidate |
|---|---|---|
| Automatic screen filter / strainer | Plant supply | Self-cleaning/backwash; size mesh to effluent and downstream passages; Amiad Filtomat or equivalent |
| Centrifugal pumps with VFD | Plant and hydraulic circuit | 473 m³/h combined nominal flow; duty/standby configuration; head determined by site hydraulics |
| Supply and return pipelines | Between facilities | Preliminary 300 mm internal diameter each; pressure-rated HDPE or compatible steel; insulation where needed |
| Gasketed plate-and-frame exchanger | Data center | Approximately 5 MW thermal duty at selected temperatures; cleanable wide-gap passages, e.g. Alfa Laval WideGap family |
| Coolant distribution units (CDUs) | Data center | OEM-compatible fluid, temperature, pressure and flow; multiple redundant units, e.g. Vertiv CoolChip family |
| Cold plates and rack manifolds | Server racks | Existing GPU liquid cooling, specified by server manufacturer |
| Motorized butterfly/isolation/check valves | Both sites | Pressure-rated; fail-safe position selected through hazard analysis |
| Water-source industrial heat pump | Plant return | Sized to measured heating demand; illustrative 2 MW heating output, COP 4; e.g. GEA RedGenium family |
| Digester heating exchanger and circulation pump | Plant | Separate closed heating-water circuit; retain existing heating backup |
| Buffer tank / expansion equipment | Appropriate circuit | Optional short-term thermal buffering, expansion and hydraulic decoupling; not a permanent heat sink |
| Dry cooler / chiller | Clean data center circuit | Independent backup sized for full critical cooling duty under design weather; residual heat rejection at plant if recirculating |
| PLC and industrial edge PC | Both sites | Local interlocks, supervisory optimization and telemetry; Siemens SIMATIC or equivalent |
| VFDs, MCCs, electrical protection, UPS and networking | Both sites | Industrial-rated motor controls, protected control power, communications and local fallback |

Vendor starting points: [Amiad](https://amiad.com/), [Alfa Laval](https://www.alfalaval.com/), [Vertiv](https://www.vertiv.com/), [GEA](https://www.gea.com/), [Siemens](https://www.siemens.com/). These are examples for investigation; no vendor compatibility or price is established.

## 3. How to ensure sufficiently cool treated water

Do not assume plant effluent is always cold. Measure it at the treatment plant outlet and at the data center inlet; temperature can vary with seasons, treatment and pipeline heat gain. The 18 °C nominal inlet is a hypothetical input, not a measured NYC value.

For the demo's 30 °C clean coolant supply target and assumed 3 °C minimum exchanger approach, 27 °C is the theoretical wastewater inlet cutoff for the conservative direct-cooling policy. It is not a universal limit or a guarantee of exchanger performance. Actual equipment rating, flow, both terminal temperature differences and any additional CDU exchanger approaches determine capacity.

```mermaid
flowchart TD
  A[Measure effluent inlet temperature and flow] --> B{Meets approach, flow and quality limits?}
  B -->|Yes| C[Use wastewater cooling]
  B -->|No| D[Enable independent clean-side backup cooling]
  C --> E{Server coolant meets OEM target?}
  E -->|No| D
  E -->|Yes| F[Send warmed wastewater to plant]
  D --> G[Maintain safe server cooling; isolate unsafe wastewater]
  F --> H[Extract useful heat with heat pump]
  H --> I{Residual heat and water quality acceptable for recirculation?}
  I -->|Yes| J[Recirculate with controlled makeup]
  I -->|No| K[Further heat rejection or permitted discharge]
  J --> A
```

Prefer clean-side supplemental cooling at the data center over pre-chilling the entire wastewater flow. A dry cooler can reject heat only when ambient conditions and approach permit; use a chiller if necessary. Insulated piping limits unwanted heat gain/loss. A buffer tank smooths short transients but cannot indefinitely absorb a steady 5 MW load. The heat pump cools returning effluent as it upgrades heat for digestion, but cannot guarantee a return to 18 °C when heating demand is limited.

## 4. Instrumentation and software contract

| Instrument | Placement | Measurement / purpose |
|---|---|---|
| PT100 RTD temperature transmitters | Four exchanger ports, pipeline ends, heat pump and digester loop | Temperature, approach and thermal balance |
| Electromagnetic flowmeter (e.g. Endress+Hauser Promag W) | Effluent supply/return | Flow and heat transport |
| Pressure and differential pressure transmitters | Pumps, filter and exchanger | Hydraulic condition, fouling/plugging |
| Turbidity, conductivity and pH probes | Effluent supply | Water quality trends; lab tests still required |
| Leak detection and level switches | CDU, exchanger and buffer equipment | Isolation and dry-run protection |
| Electrical power meters | Pumps, heat pump and backup cooler | Net electrical energy accounting |
| Existing biogas flow meter | Gas handling system | Baseline utilization; no automatic claim of extra gas production |

```mermaid
flowchart TD
  S[Sensors and meters] --> PLC[Local industrial PLC]
  PLC --> T[Telemetry and digital twin]
  T --> AI[Proposed forecasting and fouling model]
  AI --> OPT[Constrained optimizer]
  OPT -->|Requested setpoints| PLC
  PLC -->|Validated commands| V[VFD pumps and valves]
  PLC --> H[Heat pump and backup cooler]
  V --> SYS[Physical thermal circuits]
  H --> SYS
  SYS --> S
  PLC --> SAFE[Independent alarms and fallback]
  T --> DASH[Operator dashboard]
```

Inputs: thermal load (MW), effluent flow (MGD), supply/return and clean coolant temperatures (°C), differential pressure (kPa), water quality, digester demand (MW thermal), heat pump COP and metered electricity (MW). Outputs: requested pump speed, valve position, heat pump duty, backup cooling request, fouling alarm and isolation request. Final actuator authority belongs to the local PLC. Loss of communication must not disable protection. Current offline demo is rule-based, not trained AI; see [demo instructions](demo-guide.txt).

## 5. Locked nominal thermal and hydraulic example

| Parameter | Assumption/result |
|---|---:|
| Data center thermal load | 5.00 MW |
| Effluent flow | 3 MGD = 473 m³/h = 131.44 kg/s (water-like density) |
| Effluent supply / return | 18 / 27 °C |
| Clean coolant hot / target supply | 45 / 30 °C |
| Heat transported | 4.95 MW thermal |
| Backup rejection at data center | 0.05 MW thermal |
| Heat pump useful heating output | 2.00 MW thermal |
| Heat pump electrical input (COP 4) | 0.50 MW electrical |
| Heat extracted from effluent | 1.50 MW thermal |
| Residual effluent heat | 3.45 MW thermal |

Heat transport: Q = mass flow × 4.186 kJ/(kg·K) × temperature rise. Preliminary pipe velocity at 300 mm internal diameter is 1.86 m/s. Pump sizing requires head: P_electrical = density × gravity × volumetric flow × total head / overall efficiency. For example, 20 m head and 75% overall efficiency imply approximately 34 kW for that hydraulic duty, excluding other pumps. This head is illustrative only.

With 1.5 MW extracted at the plant and the full 3 MGD flow, the effluent temperature falls by only about 2.73 °C, from 27 °C to 24.27 °C. Returning it to 18 °C requires removing the remaining 3.45 MW (or accepting a different operating point within cooling limits). Recirculation without sufficient heat rejection causes temperature buildup.

```mermaid
flowchart LR
  A[5 MW computing heat] -->|4.95 MW| W[Warm effluent]
  A -->|0.05 MW| B[Backup cooling]
  W -->|1.50 MW| HP[Heat pump]
  E[0.50 MW electricity] --> HP
  HP -->|2 MW useful heat| D[Digester]
  W -->|3.45 MW| R[Residual heat rejection or permitted discharge]
```

These rounded steady-state estimates neglect pipeline losses, auxiliary power, fouling and detailed exchanger sizing. They are not net electricity savings, net carbon savings or field measurements.

## 6. Validation and handoff

- Person 1: use the locked energy balance, calculate impact only against a documented baseline, and investigate year-round effluent temperatures and digester demand.
- Person 2: own the component specification, exchanger interfaces, route, temperature conditioning and independent fallback design.
- Person 3: retain agreed demo defaults; use the sensor/actuator contract to guide future controller integration. Do not claim predictive AI is already implemented.
- Person 4: use the SVG architecture and nominal heat balance in the pitch; label as conceptual.

Before engineering procurement: verify effluent temperature/quality/flow profiles, server OEM coolant limits, exchanger duty and approach, hydraulic route/head, digester load, heat pump COP at actual temperatures, safe residual heat rejection, independent cooling capacity, utility authorization and discharge requirements. Complete hazard review and field testing. No hardware has been built.

