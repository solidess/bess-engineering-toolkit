# 48V / 400V / 690V Electrical Interconnection & PCS Topology Selection

Correct DC voltage matching, surge protection bonding, and PCS isolation topology prevent nuisance trips, harmonic distortion, and premature battery imbalance during commissioning.

## 1. 48V (51.2V) Parallel Battery Wiring & DC SPD Layout

When wiring two or more [SolidESS-512314FL1 (51.2 V 314 Ah, 16.07 kWh)](https://www.solidess.com/product/megsolid-solid-energy-storage-battery/) hybrid solid-state packs to single-phase [SolidESS G2S (8-10 kW)](https://www.solidess.com/product/solidess-8-10kw-single-phase-hybrid-inverter/) or [G2S-C (3-6 kW)](https://www.solidess.com/product/megsolid-single-phase-energy-storage-inverter/) hybrid inverters:

- Connect every parallel pack via **equal-length branch cables** to a central copper DC busbar so branch impedance remains balanced.
- Install dedicated branch Class-T fuses or DC MCCBs immediately adjacent to each pack positive terminal, plus a Type II DC Surge Protection Device (DC SPD) bonded to PE with minimal lead length.
- Verify charge ceiling alignment: `SolidESS-512314FL1` charges at `57.6 V` CC-CV (inside the `40-58 V DC` inverter window), whereas wheeled [SolidESS-512314](https://www.solidess.com/product/movable-lithium-battery-pack/) specifies `58.4 V` CC-CV and requires OEM charging-curve verification prior to pairing.

Full schematic walkthrough: [2x 48V (51.2V) Parallel Lithium Battery Wiring Diagram & DC SPD](https://www.solidess.com/wiring-diagram-2-48v-lithium-batteries-parallel-dc-spd/) and [Sungrow SG8.0RS / SG9.0RS / SG10RS Battery Storage Retrofit Guide](https://www.solidess.com/sungrow-sg8-0rs-sg9-0rs-sg10rs-battery-storage-retrofit/).

## 2. Modular Transformerless PCS (`PMA`) vs. Isolated PCS (`MEGA-TS`)

For three-phase `400 V AC` commercial projects, choose between rack-mounted modular efficiency and galvanic transformer ruggedness using our [Transformer-Integrated vs. Modular C&I PCS Selection Guide](https://www.solidess.com/transformer-integrated-vs-modular-energy-storage-inverter-a-ci-pcs-selection-guide/):

| Engineering Parameter | [SolidESS PMA Modular PCS](https://www.solidess.com/product/megsolid-energy-storage-inverter/) | [SolidESS MEGA-TS Isolated PCS](https://www.solidess.com/product/megsolid-power-conversion-system/) | [SolidESS R30KH3-R50KH3 Hybrid](https://www.solidess.com/product/megsolid-three-phase-hybrid-inverter/) |
| :--- | :--- | :--- | :--- |
| Rated AC Power | 80 / 105 / 125 kW | 30 / 50 / 100 / 150 / 250 / 500 kW | 30 / 40 / 50 kW |
| Topology & Isolation | 4U/5U transformerless 4-leg modular | Built-in low-frequency isolation transformer | 4 MPPT HV hybrid, dual 80 A battery ports |
| DC Battery Window | 615-950 V (`3W+PE`) / 650-950 V (`3W+N+PE`) | 250-950 V DC (model dependent) | 150-800 V DC |
| Max Efficiency & THD | 98.7% max eff.; `THDi < 2%` | 96.3%-97.5% max eff.; `THDi < 3%` | `THDi < 3%`; off-grid `THDu < 2%` |
| Overload / Switching | `<=110%` cont., `<20 ms` charge/discharge | `110%` long-term overload | `<10 ms` published backup switching |
| Best Engineering Fit | High-efficiency cabinets, 100% unbalanced `3W+N+PE` | Inductive motor loads, weak grids, microgrids | Small-to-mid C&I PV+BESS backup |

## 3. AC-Coupled Retrofit & Voltage Alignment

- Confirm grid voltage matching before RFQ freeze: standard `400 V AC 3W+N+PE` across `ESSA`, `ESSC`, `PMA`, and `MEGA-TS`; order-configured `480 V / 400 V` on [SolidESS 261kWh C&I ESS](https://www.solidess.com/product/megsolid-solid-liquid-energy-storage/); `690 V AC` + MV step-up transformer on [SolidESS-5000INTL](https://www.solidess.com/product/megsolid-containerized-energy-storage-system-5000intl/).
- Review legacy solar retrofit rules in our [AC-Coupled Energy Storage Retrofit Guide](https://www.solidess.com/ac-coupled-energy-storage-retrofit-guide/) and [Energy Storage Inverter & PCS Supplier Qualification Guide](https://www.solidess.com/energy-storage-inverter-supplier/).
