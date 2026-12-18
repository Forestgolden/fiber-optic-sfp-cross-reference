# Optical Fiber, Outdoor Cable & SFP/QSFP Transceiver Open Cross-Reference (CSV)

Structured, machine-readable engineering reference datasets covering **ITU-T single-mode/multimode optical fiber standards**, **outdoor telecom cables (ADSS, OPGW, GYTA, GYTS, GYTA53, FTTH drop, air-blown micro-duct)**, and **1G–800G MSA optical transceiver OEM cross-references** (Cisco, Arista, Juniper, Huawei, Dell, HPE, MikroTik).

Maintained by the engineering team at **[Fiber & SFP](https://fiberandsfp.com)** — interactive lookup, optical link-budget calculator, and factory-direct technical datasheets.

## Included Open CSV Datasets

| File | Coverage | Key Fields |
|---|---|---|
| [`datasets/itu-fiber-standards.csv`](datasets/itu-fiber-standards.csv) | ITU-T G.652.D, G.657.A1/A2/B3, G.655, G.654.E & OM3/OM4/OM5 | Attenuation (dB/km), MFD, macro-bending radius, dispersion |
| [`datasets/oem-transceiver-crossref.csv`](datasets/oem-transceiver-crossref.csv) | 1G SFP, 10G SFP+, 25G SFP28, 100G QSFP28, 400G QSFP-DD, 800G OSFP | OEM part numbers, wavelength, reach, fiber type, DDM/DOM |
| [`datasets/fiber-cable-sfp-catalog.csv`](datasets/fiber-cable-sfp-catalog.csv) | 48 core optical fiber, outdoor cable & transceiver families | SKU, form factor, span/reach, jacket/connector, spec URL |

## Interactive Tools & Engineering Guides

- **Interactive OEM Compatibility Matrix**: https://fiberandsfp.com/compatibility
- **Free Optical Link Budget & PON Split Calculator**: https://fiberandsfp.com/calculator
- **Engineering Guides Hub**: https://fiberandsfp.com/guides
  - [OPGW vs ADSS High-Voltage Fiber Cable Selection](https://fiberandsfp.com/guides/opgw-vs-adss-high-voltage-fiber-cable-selection)
  - [SFP DDM/DOM Optical Diagnostics & Link Troubleshooting](https://fiberandsfp.com/guides/ddm-dom-optical-transceiver-diagnostics-troubleshooting-guide)
  - [Fiber Cable & SFP Export Customs, ISPM 15 Drums & Logistics Guide](https://fiberandsfp.com/guides/fiber-cable-sfp-transceiver-export-customs-logistics-guide)
  - [ITU-T G.652.D vs G.657.A1 vs G.657.A2/B3 Fiber Comparison](https://fiberandsfp.com/guides/g652d-vs-g657a1-vs-g657a2-optical-fiber-comparison)

## Independent Compatibility Notice

Fiber & SFP is an independent MSA-compliant manufacturer and is not affiliated with, endorsed by, or an authorized distributor of Cisco, Arista, Juniper, Huawei, Dell, HPE, or MikroTik. OEM part numbers are referenced strictly for objective engineering cross-reference.

## Technical Contact & License

- Website: https://fiberandsfp.com
- Engineering RFQ Desk: `sales@fiberandsfp.com` | WhatsApp: `+86 130 4930 1888`
- Dataset License: [CC BY 4.0](LICENSE)


## Latest Interactive Tools & Reference Guides (v1.1.0)

- **Live HTML Reference Portal**: https://forestgolden.github.io/fiber-optic-sfp-cross-reference/
- **Open Optical Link Budget & Transceiver Selector Calculator**: https://fiberandsfp.com/calculator
- [Optical Link Budget & Wavelength Calculator (850/1310/1550nm)](https://fiberandsfp.com/calculator) — Compute fiber attenuation, splice/connector loss, power margin, and matched vendor P/N.
- [Cisco, Arista, Juniper & Aruba 10G/100G Transceiver Coding Guide](https://fiberandsfp.com/guides/cisco-arista-juniper-10g-100g-sfp-qsfp28-compatibility-coding-guide) — EEPROM A0h/A2h coding, CMIS 5.0, RS-FEC interoperability & CLI troubleshooting.
- [FTTH ADSS, GYTA, G.652.D & G.657.A1 Cable BOM & Export Guide](https://fiberandsfp.com/guides/ftth-adss-gyta-g652d-g657a1-fiber-cable-bom-export-guide) — Drum sizing, 40HQ loading capacity, ISPM 15 wooden drums, and HS 8544.70 customs guide.
- [DDM/DOM Optical Transceiver Diagnostics Troubleshooting](https://fiberandsfp.com/guides/ddm-dom-optical-transceiver-diagnostics-troubleshooting-guide) — Tx/Rx optical power thresholds, temperature alarms, and dirty-ferrule diagnosis.
