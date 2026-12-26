# C&I & Utility BESS Sizing, Civil Foundation Loads & Thermal Architecture

Selecting stationary energy storage across commercial factories, industrial parks, telecom hubs, and utility substations requires aligning peak demand power (`kW`), usable dispatch duration (`kWh`), site bus voltage, ambient climate, and civil slab bearing capacity.

## 1. Civil Foundation & Footprint Screening Schedule

All containerized systems concentrate vertical weight onto ISO corner castings or perimeter rails rather than uniform dead load (UDL). Always issue Civil Issued-for-Construction (IFC) drawings using geotechnical soil reports, anchor-bolt seismic calculations, and our [Outdoor BESS Concrete Foundation Design Checklist for EPCs](https://www.solidess.com/outdoor-bess-foundation-design-inputs-epcs-must-request/).

| Model Code | Class | Rated Output | Dimensions (W x D x H mm) | Footprint | Published Mass | Enclosure & Ambient |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ESSA0050B-0100` | Air C&I Cabinet | 50 kW / 100.35 kWh | 1770 x 1510 x 2270 | 2.67 m2 | 2,400 kg | IP54, 0 to +45 C |
| `ESSA0100B-0215` | Air C&I Cabinet | 100 kW / 215.04 kWh | 2460 x 1560 x 2425 | 3.84 m2 | 3,900 kg | IP54, 0 to +45 C |
| `SolidESS 261kWh ESS` | Liquid C&I Cabinet | 125 kVA / 261.24 kWh | 1300 x 1350 x 2200 | 1.76 m2 | Confirm on GA | IP54, -20 to +55 C |
| `ESSC0500B-1000` | 20ft Air Container | 500 kW / 1.0752 MWh | 6058 x 2438 x 2896 | 14.77 m2 | 21,000 kg | IP54, 0 to +45 C |
| `ESSC1000B-2000` | 40ft Air Container | 1000 kW / 2.1504 MWh | 12192 x 2438 x 2896 | 29.72 m2 | 38,000 kg | IP54, 0 to +45 C |
| `SolidESS-5000INTL` | 20ft Liquid Utility | 2700 kW / 5.0159 MWh | 6058 x 2438 x 2896 | 14.77 m2 | 43,000 kg | IP55, -30 to +55 C |

## 2. Cabinet vs. Container Selection Thresholds

- **55 kWh to 215 kWh (Air-Cooled Outdoor C&I):** Deploy [ESSA Series Outdoor Cabinets](https://www.solidess.com/product/outdoor-cabinet-energy-storage-system/) for temperate commercial sites prioritizing simple HVAC maintenance and direct `400 V AC 3W+N+PE` tie-in.
- **261 kWh to 2.6 MWh (Liquid-Cooled Modular C&I):** Deploy [SolidESS 261kWh 125kVA Liquid-Cooled C&I ESS](https://www.solidess.com/product/megsolid-solid-liquid-energy-storage/) (`1.76 m2` footprint, up to 10 cabinets parallel subject to switchgear and local fire separation) when yard space is constrained, ambient temperatures reach `-20 C to +55 C`, or `480 V` ordered AC configuration is required.
- **1 MWh to 2.15 MWh (Air-Cooled ISO Containers):** Consolidate AC switchgear using [ESSC0500B-1000 / ESSC1000B-2000](https://www.solidess.com/product/containerized-energy-storage-system/) — see our comparison on [Multi-Cabinet 800 kWh Stacks vs. 1 MWh Containerized BESS](https://www.solidess.com/sungrow-powerstack-800cs-st836kwh-vs-1mwh-bess-container/).
- **5 MWh+ Utility & Heavy Industrial Blocks:** Standardize on [SolidESS-5000INTL 2.7 MW / 5.0159 MWh](https://www.solidess.com/product/megsolid-containerized-energy-storage-system-5000intl/) (`6 x 450 kW` modular PCS strings, `690 V AC` into a dedicated MV step-up transformer).

## 3. Additional EPC Sizing References

- [C&I Hybrid Solid-State Energy Storage Guide (2026)](https://www.solidess.com/ci-solid-state-energy-storage-guide-2026/)
- [Commercial Battery Storage Systems Sizing Guide](https://www.solidess.com/commercial-battery-storage-systems-guide/)
- [Containerized BESS Engineering Guide (1 MWh to 5 MWh)](https://www.solidess.com/battery-energy-storage-system-container-guide/)
- [Industrial Battery Backup Systems for Factories](https://www.solidess.com/industrial-battery-backup-systems-factory/)
- [Telecom Battery Backup Systems Guide (-48V DC & AC Hubs)](https://www.solidess.com/telecom-battery-backup-systems-guide/)
- [Real-World C&I Application Cases](https://www.solidess.com/bess/application-cases/)
