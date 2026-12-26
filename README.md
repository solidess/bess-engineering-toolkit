# SolidESS BESS Engineering Toolkit & Read the Docs Source

Open-source preliminary sizing scripts, civil foundation screening CSV schedules, PCS topology comparison matrices, and Read the Docs technical engineering documentation for **SolidESS (MegSolid)** stationary hybrid solid-state BESS (`16 kWh` to `5.0159 MWh`).

- **Official Website:** [https://www.solidess.com/](https://www.solidess.com/)
- **Interactive Sizing Portal (GitHub Pages):** [https://solidess.github.io/](https://solidess.github.io/)
- **Full Engineering Docs (Read the Docs):** [https://solidess.readthedocs.io/](https://solidess.readthedocs.io/)
- **2026 Full BESS Product Catalog (PDF):** [SolidESS-2026-Full-BESS-Product-Catalog.pdf](https://www.solidess.com/wp-content/uploads/2026/12/SolidESS-2026-Full-BESS-Product-Catalog.pdf)
- **Canonical Machine Specs:** [https://www.solidess.com/llms-full.txt](https://www.solidess.com/llms-full.txt)

## Contents

- `src/solidess_sizing.py` — Zero-dependency Python 3 CLI for preliminary C&I and utility BESS sizing, AC bus matching (`230V / 400V / 480V / 690V`), footprint, and screening UDL dead-load calculations.
- `data/SolidESS_2026_BESS_Civil_Foundation_and_Footprint_Schedule.csv` — Verified dimensions, footprints, masses, IP ratings, and civil screening notes across `ESSA`, `261kWh`, `ESSC`, and `5000INTL`.
- `data/SolidESS_2026_PCS_and_Hybrid_Inverter_Topology_Comparison.csv` — Electrical comparison across `G2S-C`, `G2S`, `R30-R50KH3`, `PMA`, and `MEGA-TS` topologies.
- `docs/` — Source Markdown files powering [solidess.readthedocs.io](https://solidess.readthedocs.io/).

## Quick Start

```bash
python src/solidess_sizing.py --kw 250 --kwh 520 --voltage 400 --cooling liquid
```

## License

MIT License (code) / CC BY 4.0 (engineering reference tables and documentation).
