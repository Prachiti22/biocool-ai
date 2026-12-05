# BioCool AI

> **Your waste cools AI. AI's waste helps treat yours.**

**NYC sustainability hackathon | Team of four | Final deadline: 3:00 PM EST, December 5, 2026**

**Status:** Concept design and proposed software simulation. No physical prototype, trained controller, site agreement or field results are claimed.

## 1. What we are building

BioCool AI is a proposed hardware and software system connecting a liquid-cooled data center to a municipal wastewater treatment plant. Treated, non-potable water carries heat from the data center back to the plant. A heat pump upgrades that heat for sludge digestion. The digester produces biogas from organic waste; recovered heat supports the process and may reduce the fuel burned to heat it.

The product comprises two modular thermal exchange units, supply and return pipelines, sensors, pumps, control valves, and an intelligent supervisory controller. The treatment plant and data center are existing or hypothetical partner infrastructure, not things we are constructing for the hackathon.

**Problem:** Data centers need reliable cooling; wastewater facilities have large effluent streams and useful heating demands. Can we connect them and reduce net freshwater use and energy consumption while preserving reliability?

**NYC relevance:** NYC DEP operates 14 wastewater resource recovery facilities treating approximately 1.3 billion gallons daily [1]. Newtown Creek is a candidate to investigate, not a confirmed pilot or partner.

**Differentiation:** Wastewater/data-center integration already has research precedent [2]. Our proposed contribution is a modular two-liquid interface with predictive thermal control, fouling diagnostics and coordinated energy accounting for NYC. Do not claim a world-first invention.

## 2. Locked architecture: everyone uses this version

1. Sewage arrives at the treatment plant, which separates treated effluent from organic sludge.
2. Filtered, treated non-potable water is pumped to a data center.
3. A plate heat exchanger transfers heat from the isolated server coolant into the treated wastewater. The fluids never mix.
4. Heated treated water is pumped back to a dedicated heat recovery station at the treatment plant, not to the raw sewage inlet.
5. A water-source heat pump extracts and upgrades the low-temperature heat, using electricity. A separate heating-water circuit delivers useful heat to the digester.
6. Organic sludge is digested by microorganisms, producing biogas. Recovered heat may displace existing digester heating fuel. Biogas may be used for fuel, heat or electricity depending on existing equipment.
7. After heat recovery, cooled effluent is reused or discharged as permitted. If it is to be recirculated as coolant, it must be cooled sufficiently, with makeup water and water-quality control. Excess heat needs a safe rejection pathway.

### Diagram A — Original team concept, corrected to two liquids

![Two-liquid notebook concept](diagrams/two-liquid-concept.png)

*Concept sketch. The diagrams below specify additional details omitted from the sketch: organic sludge feed, heat pump electricity, independent digester heating loop, backup cooling and effluent outlet.*

### Diagram B — Overall circular infrastructure

```mermaid
flowchart LR
    RAW[Municipal sewage] --> WW[Wastewater treatment plant]
    WW --> FILTER[Effluent filtration]
    FILTER -->|Cool treated non-potable water| HX[Data center heat exchanger]
    GPU[GPU servers] -->|Hot clean coolant| HX
    HX -->|Cooled clean coolant| GPU
    HX -->|Warm treated wastewater| HP[Plant heat recovery and heat pump]
    ELEC[Electricity] --> HP
    HP -->|Useful heat via separate heating circuit| DIG[Anaerobic digester]
    WW -->|Organic sludge| DIG
    DIG --> GAS[Biogas collection]
    GAS --> USE[Fuel, heat or electricity]
    HP --> OUT[Cooled effluent: reuse or permitted discharge]
    OUT -.->|Optional recirculation after cooling and quality checks| FILTER
    HX -.-> BACK[Independent backup cooling]
    classDef water fill:#dceeff,stroke:#2876b5,color:#172f45;
    classDef heat fill:#ffead7,stroke:#c46b28,color:#542c10;
    classDef gas fill:#def3e7,stroke:#27815c,color:#173f30;
    class FILTER,HX,OUT water;
    class GPU,HP heat;
    class DIG,GAS,USE gas;
```

### Diagram C — Data center: two liquids, no mixing

```mermaid
flowchart LR
    subgraph WATER[External treated wastewater circuit]
      W1[Plant supply: 18 C] --> F[Filter and variable-speed pump]
      F --> A[Wastewater side of exchanger]
      A --> W2[Plant return: about 27 C]
    end
    subgraph SERVER[Internal closed server coolant circuit]
      G[GPU cold plates] -->|Hot clean coolant: 45 C| B[Clean coolant side of exchanger]
      B --> C[Backup cooler or bypass]
      C -->|Target supply: 30 C| G
    end
    B -.->|Heat only through metal plates| A
    classDef water fill:#dceeff,stroke:#2876b5,color:#172f45;
    classDef heat fill:#ffead7,stroke:#c46b28,color:#542c10;
    class W1,F,A,W2 water;
    class G,B heat;
```

The temperature labels are illustrative, not NYC measurements. The two exchanger-side boxes represent one physical exchanger. The server coolant never travels to the wastewater plant.

### Diagram D — Plant-side recovery and biogas

```mermaid
flowchart TD
    W[Warm treated effluent from data center] --> HP[Water-source heat pump]
    E[Electricity] --> HP
    HP -->|Cooled effluent| R[Reuse or permitted discharge]
    HP -->|Heating-water supply| DH[Digester heating exchanger]
    DH -->|Heating-water return| HP
    S[Organic sludge from treatment plant] --> D[Anaerobic digester]
    DH -.->|Useful heat maintains temperature| D
    D --> B[Biogas]
    B --> U[Existing gas processing or CHP]
    D --> DS[Digestate for existing processing]
```

Heat is **not** converted directly into biogas. Organic matter is the energy source; recovered heat supports digestion. Existing biogas production is not counted as a new benefit.

### Diagram E — Hardware and software integration

```mermaid
flowchart TD
    S[Temperature, flow, pressure, turbidity and power sensors] --> PLC[PLC and local data acquisition]
    PLC --> T[Telemetry and thermal digital twin]
    T --> P[Predict load and detect fouling]
    P --> O[Constrained energy and water optimizer]
    O -->|Proposed setpoints| PLC
    PLC -->|Safety-approved commands| A[Pump drives, valves, heat pump, backup cooler]
    A --> F[Physical thermal system]
    F --> S
    PLC -->|Independent alarms and interlocks| SAFE[Fallback and backup cooling]
    T --> DASH[Operator dashboard and impact metrics]
```

Today: physics-based simulation and rule-based control are sufficient. Predictive ML is a proposed next stage unless a model is actually trained and evaluated before submission.

## 3. Four roles — ownership and handoffs

| Owner | Responsibility | Final output | Who needs it |
|---|---|---|---|
| Person 1 — Research & sustainability | Validate problem, prior art, NYC statistics, impact metrics and citations | 2 slides; assumptions and impact figures | Persons 2, 3, 4 |
| Person 2 — Hardware & systems design | Own the physical architecture, components, sensor interface and heat balance | 2 slides; diagrams and hardware/software contract | Persons 1, 3, 4 |
| Person 3 — Software & AI | Build digital twin, controller logic, dashboard and scenario demo | Working simulation or offline backup; demo screenshot | Persons 1, 4 |
| Person 4 — Product & pitch | Own shared deck, narrative, SDGs, pilot proposal, final integration and submission | Final pitch deck and rehearsed presentation | Everyone |

### Person 1 — Research and sustainability

- [ ] Verify the NYC wastewater statistic and the 2026 research precedent using references below.
- [ ] Explain data center cooling water demand and plant heating demand. Distinguish electricity from thermal energy.
- [ ] Use the locked example in section 5; calculate potential displaced heating fuel and explain the baseline.
- [ ] Identify metrics: potable water avoided, net electricity, useful heat, net emissions, fuel displaced and costs.
- [ ] Send Person 4 citations, caveats and two slides; send Person 3 any updated assumptions explicitly.

Do not use total DEP energy consumption as wastewater-only consumption. Do not equate wastewater throughput with drinking-water savings or heat transported with electricity savings.

### Person 2 — Hardware and systems design

- [ ] Use diagrams A–E; the overall cycle and two-liquid exchanger are the priority.
- [ ] Label the components in section 4 and explain why the liquids remain separated.
- [ ] Send Person 3 the shared input/output contract and locked thermal assumptions immediately.
- [ ] Validate the example heat balance and explain that heat-pump electricity is an additional input.
- [ ] Prepare one slide on hardware and one on how it works and stays safe; send to Person 4.

No CAD, manufacturing detail, equipment purchase or physical build required.

### Person 3 — Software and AI

- [ ] Build a small Streamlit app or equivalent browser simulation with sliders for thermal load, wastewater flow and temperature, heat demand and heat pump COP.
- [ ] Use the equations in section 5; show heat transported, backup cooling, useful heat and heat pump electricity separately.
- [ ] Demonstrate nominal conditions, hot/low-flow wastewater and low digester demand.
- [ ] Provide operator alerts for insufficient cooling, dirty filter or excess heat, using explicit thresholds.
- [ ] If time permits, add a synthetic-data predictive model and label it accurately. Otherwise show the AI architecture as future work.
- [ ] Send a screenshot, numbers and the demo link/file to Person 4. Keep an offline screenshot in case the demo fails.

### Person 4 — Product, pitch and final submission

- [ ] Create the shared deck immediately; use the slide order in section 8.
- [ ] Integrate the team diagrams, citations, impact results and demo screenshot as they arrive.
- [ ] Explain the buyer: data center operator and wastewater utility; propose an investigation near an NYC treatment plant, not a confirmed installation.
- [ ] Own the final claims review, SDG alignment, rehearsals and submission.
- [ ] Ensure the same values and cycle appear on all slides.

### Diagram F — Team collaboration

```mermaid
flowchart LR
    R[1 Research and impact] -->|Sources and assumptions| H[2 Hardware]
    R -->|Baseline and impact metrics| S[3 Software]
    H -->|Architecture and sensor contract| S
    S -->|Scenario outputs| R
    R -->|Cited impact slides| P[4 Pitch and product]
    H -->|Hardware diagrams and feasibility| P
    S -->|Demo and screenshot| P
    P --> F[One final presentation]
    F --> REV[All four review and rehearse]
```

## 4. Hardware bill of functions (conceptual)

| Component | Location | Function |
|---|---|---|
| Effluent filter/strainer | Plant supply | Reduce suspended solids and protect the exchanger |
| Supply/return pipelines | Between sites | Carry treated water; insulate as needed to limit heat loss |
| Variable-speed pumps and motorized valves | Both sites | Regulate flow and bypass equipment |
| Plate or suitable cleanable heat exchanger | Data center | Separate server coolant from effluent while exchanging heat |
| Coolant distribution unit (CDU) | Data center | Circulate conditioned coolant to server cold plates |
| Independent backup cooling | Data center | Meet cooling load when reclaimed-water system is unavailable |
| Water-source heat pump | Plant return | Raise low-grade recovered heat to useful temperature |
| Heating-loop exchanger and optional thermal storage | Plant | Deliver heat to digesters and buffer demand |
| Temperature, flow and differential pressure sensors | Both sites | Quantify thermal performance and detect fouling |
| Water-quality and leak sensors | Both sites | Identify unsafe chemistry, contamination or leakage |
| Power meters | Both sites | Measure pump, heat pump and backup electrical consumption |
| PLC, edge computer and communication gateway | Both sites | Acquire telemetry, optimize setpoints and enforce safety |
| Anaerobic digesters and gas handling | Plant, existing assets | Produce and utilize biogas from organic matter |

### Shared hardware/software interface

| Input from physical system | Unit | Output or decision |
|---|---|---|
| Data center thermal load | MW | Required heat removal |
| Effluent supply/return temperatures | °C | Measured heat transport |
| Effluent flow | MGD or kg/s | Pump setpoint |
| Clean server coolant temperatures | °C | Cooling and backup request |
| Filter/exchanger pressure drop | kPa | Fouling warning or inspection |
| Digester heat demand | MW thermal | Heat pump setpoint |
| Heat pump COP and electricity | dimensionless / MW | Energy consumption |
| Turbidity, conductivity, leaks | site-specific | Alarm and isolation request |

**Safety:** The PLC, not an LLM, enforces temperature, flow and pressure limits. If sensors fail or heat rejection is insufficient, the PLC isolates the affected circuit and invokes independent cooling. Site-specific limits remain to be engineered.

## 5. Shared engineering assumptions and example

Use this scenario on all slides and in the demo. It supersedes earlier examples that assumed direct heat recovery at the data center.

| Parameter | Illustrative assumption |
|---|---:|
| Data center heat load | 5 MW thermal |
| Treated wastewater flow | 3 million US gallons/day (MGD) |
| Wastewater supply temperature | 18 °C |
| Maximum example temperature rise at data center | 9 °C |
| Wastewater return temperature at full assumed rise | 27 °C |
| Server coolant hot / target supply | 45 / 30 °C |
| Water specific heat | 4.186 kJ/(kg·K) |
| Plant useful heating demand | 2 MW thermal |
| Heat pump heating COP | 4 (assumed) |
| Digester operating temperature | approx. 35 °C (example) |
| Heating-loop supply temperature | approx. 45 °C (example) |
| Pipeline heat loss | 0 for first-pass example only |

### Heat transfer calculation

```text
Mass flow = 3,000,000 × 3.78541 / 86,400 ≈ 131.44 kg/s
Heat transport capacity = mass flow × specific heat × temperature rise
                        ≈ 131.44 × 4.186 × 9 / 1,000
                        ≈ 4.95 MW thermal
Backup thermal load    ≈ 5 − 4.95 = 0.05 MW (idealized)
```

A convenient conversion: `capacity_MW = 0.1834 × flow_MGD × delta_T_C`.

**Heat pump accounting:** A heating COP of 4 means 2 MW of useful heating requires 0.50 MW electricity and extracts 1.50 MW from the returning wastewater. Thus only 1.50 MW of the approximately 4.95 MW transported is recovered in this example. Approximately 3.45 MW remains in the effluent and must be safely discharged or rejected before recirculation. This is not a fully closed thermal loop at the assumed demand.

| Energy pathway | Example MW |
|---|---:|
| Data center heat load | 5.00 |
| Heat transported by wastewater | 4.95 |
| Backup heat rejection at data center | 0.05 |
| Heat extracted from wastewater by plant heat pump | 1.50 |
| Electricity supplied to heat pump | 0.50 |
| Useful digester heat output | 2.00 |
| Residual heat in effluent | 3.45 |

### Diagram G — Example heat balance

```mermaid
flowchart LR
    GPU[5.00 MW server heat] -->|4.95 MW| WATER[Returning effluent]
    GPU -->|0.05 MW| BACK[Backup cooler]
    WATER -->|1.50 MW extracted| HP[Heat pump]
    E[0.50 MW electricity] --> HP
    HP -->|2.00 MW useful heat| D[Digester heating]
    WATER -->|3.45 MW residual heat| OUT[Safe discharge or further cooling]
```

All figures are hypothetical, rounded and exclude exchanger losses, pipeline losses, other pump electricity and actual permit restrictions. They are not a prediction for Newtown Creek.

### Software simulation contract

```python
# First-pass steady-state model; not a validated design or trained AI.
# Inputs must be nonnegative; heating COP must exceed 1.
# Illustrative temperature approach and temperature-rise limits.
allowed_rise = max(0, min(9, coolant_hot_C - wastewater_in_C - 3))
# If the wastewater is too warm to meet the coolant supply target,
# backup cooling may still be required even when heat capacity appears adequate.
# For MVP, use a conservative cutoff instead of claiming a full exchanger model.
if wastewater_in_C >= coolant_supply_target_C - 3:
    allowed_rise = 0
capacity = 0.1834 * flow_MGD * allowed_rise
transported = min(load_MW, capacity)
backup_thermal = max(0, load_MW - transported)
return_C = wastewater_in_C + transported / (0.1834 * flow_MGD) if flow_MGD > 0 else wastewater_in_C
arriving_heat = transported * (1 - pipeline_loss_fraction)
useful_heat = min(digester_demand_MW, arriving_heat / (1 - 1 / COP))
heat_pump_electricity = useful_heat / COP
extracted_heat = useful_heat - heat_pump_electricity
residual_heat = max(0, arriving_heat - extracted_heat)
```

Suggested three demo scenarios:

| Scenario | Changed parameter | What should happen |
|---|---|---|
| Normal operation | Defaults above | About 4.95 MW transported, 2 MW useful heating |
| Low wastewater flow | 1 MGD | More independent backup cooling required |
| Low digester demand | 0.5 MW | Less heat recovered, more residual heat to reject |

The proposed AI forecasts loads and fouling risk and optimizes flow and heat pump output against actual electrical costs, carbon intensity and safety constraints. The MVP only demonstrates the physics and control policy.

## 6. Impact and SDGs

| Metric | How we would measure it |
|---|---|
| Freshwater avoided | Baseline potable cooling-water use minus proposed potable cooling-water use; account for makeup and treatment |
| Useful heat recovered | Metered heat delivered to the digester |
| Heating fuel displaced | Useful heat divided by existing heater efficiency, capped at actual baseline fuel use |
| Net electricity | Proposed pumps, heat pump, filtration and backup cooling versus baseline cooling and heating electricity |
| Net greenhouse gas emissions | Baseline emissions minus proposed emissions; use actual fuel type and grid factors |
| Reliability | Cooling uptime and temperature excursions |
| Biogas available for other uses | Measure gas formerly burned for heating that is genuinely freed up; do not count existing production twice |

Illustration: if 2 MW useful heating is sustained for 24 hours, it delivers 48 MWh thermal/day and consumes 12 MWh/day of heat pump electricity at COP 4, before other auxiliary loads. Net energy or carbon savings cannot be established without the baseline, demand profile and actual fuel type.

- **SDG 6 — Clean water and sanitation:** Water reuse, particularly target 6.3.
- **SDG 7 — Affordable and clean energy:** Energy efficiency and beneficial biogas use.
- **SDG 9 — Industry, innovation and infrastructure:** Resource-efficient infrastructure integration.
- **SDG 13 — Climate action:** Potential net emissions reduction, to be measured rather than assumed.

## 7. Deadline and coordination

We have a hard 3:00 PM EST cutoff. Use the remaining time for integration, not additional scope. The following is a proposed final sprint; if a checkpoint has already passed, complete that handoff immediately.

| Time (EST) | Action |
|---|---|
| By 2:45 | Everyone confirms this README's architecture and inputs. Persons 1 and 2 share facts and diagrams. Person 4 opens final deck. |
| By 2:50 | Person 3 runs nominal scenario; Person 1 checks energy accounting; Person 2 hands off hardware slides. |
| By 2:55 | Person 4 locks deck; all review claims and matching numbers. Capture demo screenshot. |
| 2:55–3:00 | Rehearse one concise pitch, check links and submit. |

**Working agreement:** One shared deck and one shared assumptions table. Do not change numbers or the cycle without telling Persons 1–4. If coding runs late, use the calculation table and screenshots instead of a live demo. If a citation is not verified, omit the claim.

## 8. Final presentation structure

| Slide | Topic | Owner |
|---|---|---|
| 1 | BioCool AI: the problem and memorable hook | 4 |
| 2 | NYC wastewater opportunity and cooling challenge | 1 |
| 3 | Proposed circular water-energy system (diagram B) | 2 |
| 4 | Two-liquid hardware, safety and heat recovery (diagrams C/D) | 2 |
| 5 | AI control and digital twin (diagram E) | 3 |
| 6 | Nominal scenario and live demo or screenshot | 3 |
| 7 | Impact, trade-offs and SDGs | 1 + 4 |
| 8 | Proposed NYC pilot, validation plan and close | 4 |

### Short speaking handoff

- Person 1: “NYC treats a large volume of wastewater every day. We want to turn that existing resource into a cooling and heat-recovery opportunity.”
- Person 2: “Our two independent liquid circuits transfer heat without mixing. Treated wastewater carries computing heat back to the plant, where a heat pump upgrades it for digestion.”
- Person 3: “Our simulation shows how changing flow, temperature and heat demand changes the system's operating requirements. Predictive control is our proposed next stage.”
- Person 4: “BioCool AI is a proposed bridge between digital and municipal infrastructure. Our next step is a site-specific pilot study to verify environmental and economic benefits.”

## 9. Risks and validation before real deployment

| Risk or unknown | Proposed response |
|---|---|
| Water quality, scaling and fouling | Site water tests, suitable materials, filtration, cleaning and differential-pressure monitoring |
| Loss of flow or cooling | Independent backup cooling, alarms and isolation valves |
| Heat pump electricity outweighs savings | Compare net energy and carbon under realistic seasonal COP and heat demand |
| Excess heat / thermal discharge | Permitted outfall or supplemental heat rejection; no uncontrolled discharge |
| Pipeline distance, capital cost and heat loss | Screen nearby data centers and plants; survey routes and hydraulic needs |
| Digester demand mismatch | Modulate heat recovery; retain existing heating and consider other heat sinks |
| AI errors | Deterministic PLC safety limits and validated fallback logic |
| Regulatory and commercial feasibility | Engage utility and data center operators; validate permits, rights and contracts |

## 10. Sources and reference links

1. NYC DEP, [Wastewater Treatment Plants](https://www.nyc.gov/site/dep/water/wastewater-treatment-plants.page) — verified citywide facility count and wastewater volume.
2. [Global data–water symbiosis reduces AI infrastructure's carbon and water footprint](https://doi.org/10.1016/j.ese.2026.100702), *Environmental Science and Ecotechnology*, 2026 — scientific precedent and prior art; [open-access full text](https://pmc.ncbi.nlm.nih.gov/articles/PMC13147368/).
3. NYC DEP, [Wastewater Treatment System](https://www.nyc.gov/site/dep/water/wastewater-treatment-system.page) — NYC context.
4. [United Nations Sustainable Development Goals](https://sdgs.un.org/goals) — official SDG framework.

Sources 1–2 establish context and research precedent, not the performance of our proposed installation. All numerical design inputs in section 5 were selected as illustrative team assumptions.

---

**Submission standard:** One coherent architecture, four coordinated contributions, explicit assumptions, an honest simulation, and no unsupported performance claims.
