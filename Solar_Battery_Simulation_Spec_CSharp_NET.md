# Solar Battery Simulation Tool — Combined Requirements Specification
## C# .NET Core Implementation

This document defines the complete functional and technical requirements for a C# .NET implementation
of the Solar Battery Simulation Tool, including AC-coupled, DC-hybrid modelling, tariff handling,
scenario configuration, and orientation-biased extra PV modelling (Option A).

---

## 1. Purpose
Build a local, command-line simulation tool in C# .NET that models household electricity costs over a full 12-month period using 5-minute interval data, comparing multiple scenarios configured via YAML.

The tool must support:
- PV-only (no battery)
- AC-coupled battery modelling (net-based)
- DC-coupled / hybrid modelling (explicit PV/load flows, Neovolt-style)
- Tariff plans (flat and TOU)
- Optional orientation bias for additional panels (Option A: east/west time-shift)
- Output CSVs suitable for Excel.

## 2. Target User Experience
The user should be able to:
1. Unzip the repository
2. Drop in `data/usage.csv`
3. Edit YAML configs if desired
4. Run one command
5. Open the output CSVs in Excel

No GUI is required.

## 3. Tech Stack & Project Layout
- Runtime: .NET 8 (or .NET 6+ acceptable)
- OS: Cross-platform

Dependencies:
- YamlDotNet
- CsvHelper

Repository layout:
```
/src/SolarBatterySim
/config
/data
/outputs
```

## 4. Inputs

### 4.1 Usage CSV
Required columns:
- Date (day-first)
- ConsumedDirectlyWh
- EnergyFromGridWh
- PVProductionWh
- EnergyToGridWh

Assume 5-minute intervals (DT = 5/60 hours).

## 5. Data Preparation
Parse Date (day-first), sort rows, compute:
- LoadWh = ConsumedDirectlyWh + EnergyFromGridWh
- NetWh  = LoadWh - PVProductionWh
- Month  = YYYY-MM
- Day    = date only

## 6. Tariffs
Tariffs are defined in `config/tariffs.yaml`.

Support:
- Flat tariffs (AGL-style)
- TOU tariffs (Alinta, BOOST)

Implement banding rules exactly as specified in the main project discussions.

## 7. Scenario Configuration
Scenarios are defined in `config/scenarios.yaml` with:
- name
- architecture: ac | dc_hybrid
- tariff_name
- price_scheme
- pv, battery, grid, control blocks

## 8. Battery Modelling
- SOC stored in kWh
- Round-trip efficiency split evenly between charge/discharge
- SOC floor respected at all times

## 9. AC-Coupled Engine
- Net-based battery logic using NetWh
- Single symmetric power limit
- Optional grid charging during off-peak band

## 10. DC-Hybrid Engine
- Explicit PV → load → battery → grid flow
- Independent charge/discharge limits
- Optional grid top-up charging

## 11. Extra PV Modelling — Option A (Orientation Bias)
Support east- or west-biased additional panels without synthetic solar curves.

Incremental PV derived from measured PV:
- Extra PV = PV_measured × (extra_kW / base_kW)

Apply time-of-day bias factors:
- Morning: 06:00–11:00
- Midday: 11:00–14:00
- Afternoon: 14:00–18:00

Bias applies only to the incremental PV component.

Normalise biased PV so total annual extra energy equals the unbiased extra PV energy.

## 12. Outputs
Generate:
- `outputs/monthly_bills_scenarios_yaml.csv` (includes TOTAL row)
- `outputs/annual_energy_only_scenarios_yaml.csv` (includes savings vs baseline)

## 13. CLI
Run from repository root:
```
dotnet run --project src/SolarBatterySim
```

## 14. Non-Goals
- No GUI
- No outage modelling
- No battery degradation or lifecycle modelling
- No export-limit clipping enforcement
