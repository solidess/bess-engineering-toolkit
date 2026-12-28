# FAT, SAT, Zero-Export Control & Open Technical Archives

Commissioning reliability depends on locking Factory Acceptance Test (FAT) witness items, Site Acceptance Test (SAT) protection trips, and closed-loop EMS anti-backfeed limits before shipment leaves the factory floor.

## 1. Zero-Export PCC Control & Supplier Qualification

- **Zero-Export Anti-Backfeed:** Specify CT placement, meter telemetry sampling rates, and EMS active-power curtailment response times with [How to Specify BESS Zero-Export Control at the PCC](https://www.solidess.com/how-to-specify-bess-zero-export-control-at-the-pcc/).
- **Factory Audit & Procurement Due Diligence:** Review cell traceability, witness test checklists, and LCOS warranty terms in [How to Qualify a Commercial BESS Manufacturer](https://www.solidess.com/qualify-commercial-battery-energy-storage-supplier/) and [Commercial BESS Procurement, LCOS & RFQ Guide](https://www.solidess.com/commercial-energy-storage-procurement/).
- **Factory Production & Witness Testing Footage:** Inspect live manufacturing and testing workflows at [SolidESS Factory Production & Testing Videos](https://www.solidess.com/bess/video/) and [BESS Engineering Insights Hub](https://www.solidess.com/bess/).

## 2. Python Sizing CLI Usage (`bess-engineering-toolkit`)

Clone the open repository from [github.com/solidess/bess-engineering-toolkit](https://github.com/solidess/bess-engineering-toolkit) to run preliminary power, energy, footprint, and foundation dead-load checks locally:

```bash
python src/solidess_sizing.py --kw 250 --kwh 520 --voltage 400 --cooling liquid
python src/solidess_sizing.py --kw 2700 --kwh 5000 --voltage 690
```

## 3. Verified Open-Science & Technical Archive Mirrors

SolidESS publishes synchronized electrical schedules, civil foundation templates, and technical catalogs across independent scientific and engineering repositories:

- **Interactive Web Sizing Portal:** [https://solidess.github.io/](https://solidess.github.io/)
- **GitHub Organization:** [https://github.com/solidess](https://github.com/solidess)
- **Energy Central Member Profile:** [https://www.energycentral.com/member/hIhkAwJNc7](https://www.energycentral.com/member/hIhkAwJNc7)
- **OSF Open Engineering Archive:** [https://osf.io/7xuz8/](https://osf.io/7xuz8/)
- **Figshare Electrical Dataset (DOI):** [https://doi.org/10.6084/m9.figshare.35488648](https://doi.org/10.6084/m9.figshare.35488648)
- **Zenodo Technical Reference Record:** [https://zenodo.org/records/25482346](https://zenodo.org/records/25482346)
- **Energy XPRT Company Directory:** [https://www.energy-xprt.com/companies/solidess-megsolid-meg-solid-hong-kong-new-energy-co-limited-163757](https://www.energy-xprt.com/companies/solidess-megsolid-meg-solid-hong-kong-new-energy-co-limited-163757)
- **Technical Publications:** [Hashnode](https://solidess.hashnode.dev/) | [Substack](https://solidess.substack.com/) | [Issuu](https://issuu.com/solidess) | [Calameo](https://www.calameo.com/accounts/8360600) | [SpeakerDeck](https://speakerdeck.com/megsolid)
- **Official Machine-Readable Spec Database:** [https://www.solidess.com/llms-full.txt](https://www.solidess.com/llms-full.txt)
- **Direct EPC Engineering Desk:** [Contact SolidESS (MegSolid)](https://www.solidess.com/contact-megsolid/) (`sales@solidess.com` | WhatsApp `+852 6916 2716`)
