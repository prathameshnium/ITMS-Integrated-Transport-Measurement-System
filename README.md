# Integrated Transport Measurement System (Supplementary Material)

**Modular cryogenic measurement platform for electrical transport, pyroelectric, ferroelectric, photo-dielectric, and broadband dielectric / magnetodielectric characterisation** (LN₂ `80–350 K`, QD PPMS `10–370 K` up to `9 T / 14 T`, and CCR / broadband impedance stages `4–1400 K`) at UGC-DAE CSR, Mumbai Centre.

**Documentation:** [GitHub Pages](https://prathameshnium.github.io/ITMS-Integrated-Transport-Measurement-System/) · **Control Software:** [PICA Suite](https://github.com/prathameshnium/PICA-Python-Instrument-Control-and-Automation)

![Project Inception](https://img.shields.io/badge/Project_Inception-June_2022-blue?style=flat-square)
![Project Age](https://img.shields.io/badge/Project_Age-4%2B_Years-success?style=flat-square)
![Status](https://img.shields.io/badge/Status-Operational-brightgreen?style=flat-square)
[![Software](https://img.shields.io/badge/Software-PICA_Suite-blue?style=flat-square)](https://github.com/prathameshnium/PICA-Python-Instrument-Control-and-Automation)
[![Docs Build](https://github.com/prathameshnium/ITMS-Integrated-Transport-Measurement-System/actions/workflows/sphinx-build.yml/badge.svg)](https://github.com/prathameshnium/ITMS-Integrated-Transport-Measurement-System/actions/workflows/sphinx-build.yml)
[![Link Check](https://github.com/prathameshnium/ITMS-Integrated-Transport-Measurement-System/actions/workflows/link-check.yml/badge.svg)](https://github.com/prathameshnium/ITMS-Integrated-Transport-Measurement-System/actions/workflows/link-check.yml)
<!-- TODO: Re-enable Read the Docs badge and mirror link once imported on readthedocs.org (config ready in .readthedocs.yaml):
[![Read the Docs](https://img.shields.io/readthedocs/itms-integrated-transport-measurement-system/latest?style=flat-square&logo=readthedocs&logoColor=white)](https://itms-integrated-transport-measurement-system.readthedocs.io/en/latest/)
-->

The ITMS is an indigenously developed system designed for novel and advanced characterisation, implemented using a low-cost, modular experimental setup.

**Affiliation:** UGC-DAE Consortium for Scientific Research, Mumbai Centre & Savitribai Phule Pune University  
**Funding:** SERB-CRG Grant No. CRG/2022/005676  
**Facility In‑Charge:** Dr. Sudip Mukherjee, Scientist‑F

The ITMS provides the **Electrical Transport** and **Broadband Dielectric Spectrometer** facilities listed on the centre's [user facility portal](https://www.csruserportal.com/Intro/csrMumbaiFacilities) ([archived 1 Nov 2026](https://web.archive.org/web/20261101142758/https://www.csruserportal.com/Intro/csrMumbaiFacilities)).

---

## 1. Overview
The measurement system has been developed entirely in-house and is hereafter referred to as the **Integrated Transport Measurement System (ITMS)**.

This repository provides a concise **technical overview** of the ITMS, the modular cryogenic measurement platform described in the upcoming manuscript. It covers the high-level measurement capabilities, probe inserts, and operating ranges. Further details will be added following publication. Design files (schematics, CAD models, BOM) are not published.

The associated software, **[Python-based Instrument Control and Automation (PICA)](https://github.com/prathameshnium/PICA-Python-Instrument-Control-and-Automation)**, is maintained in a separate repository to ensure modularity.

## 2. Facility Capabilities
The platform combines **two operational** in-house ITMS measurement inserts (**LN₂ dewar probe**, `80 – 350 K`, and **multifunctional PPMS probe**, `10 – 370 K` in `9 T` and `14 T` Quantum Design PPMS), with a **third upgraded LN₂ insert planned**, together with an upgraded **Novocontrol broadband impedance spectrometer** (`4 – 1400 K`) and a **CCR (`4 – 325 K`) light-illumination** characterisation setup — all operated via PICA.

### Measurement Modes
1.  **DC Resistance (`10 nΩ – 10 PΩ`):** 4-wire Delta Mode (**Keithley 6221 / 2182**), general I–V / R–T (**Keithley 2400**), and high-impedance electrometry (**Keithley 6517B**).
2.  **AC Resistance / Transport:** Lock-in transport measurements (**SR830** + **Keithley 6221**).
3.  **Dielectric, Magnetodielectric & Photo-dielectric Spectroscopy:** Frequency-dependent profiling using **Keysight E4980A** (`20 Hz – 2 MHz`), including **650 nm laser** photo-dielectric measurements on the PPMS probe and light-illumination characterisation in the CCR (`4 – 325 K`).
4.  **Pyroelectric & Ferroelectric Characterisation:** Pyroelectric current to the fA level (**Keithley 6517B**), high-voltage poling up to **10 kV** (**SRS PS365**), and **P–E loops** (**Radiant Technologies Precision Multiferroic II**).
5.  **Broadband Impedance Spectroscopy:** **Novocontrol Alpha-AN + ZG4** (`3 µHz – 20 MHz`; `1 MHz – 3 GHz` with Network Analyzer; impedance `10 mΩ – 100 TΩ`; `tan δ` resolution `10⁻⁵`; `ε′`, `ε″`, electric modulus, AC conductivity, `C–V`) across **4 – 1400 K** (CCR `4 – 325 K`, LN₂ gas flow `115 – 400 K`, high-temperature attachment `RT – 1400 K`).

**Platforms & Systems:** [Closed-Cycle Refrigerator (CCR)](https://github.com/prathameshnium/ITMS-Integrated-Transport-Measurement-System/blob/main/docs/source/ccr.md) · [Instrument Rack](https://github.com/prathameshnium/ITMS-Integrated-Transport-Measurement-System/blob/main/docs/source/instrument_rack.md) · [Novocontrol Broadband Impedance Upgrade](https://github.com/prathameshnium/ITMS-Integrated-Transport-Measurement-System/blob/main/docs/source/novocontrol_upgrade.md)

**Instrument Cluster:** Keithley 2400, 6221, 2182, 6517B · Keysight E4980A · Lake Shore 350 / 340 · SR830 Lock-In Amplifier · SRS PS365 HV Supply · Radiant Technologies Precision Multiferroic II Ferroelectric Tester · Digital Oscilloscope · Novocontrol Alpha-AN + ZG4.

## 3. Measurement Inserts
The ITMS hardware uses the following in-house measurement inserts (probes):

| Component Name | Environment | Primary Application | Status |
| :--- | :--- | :--- | :--- |
| **[LN₂ Dewar Probe](https://github.com/prathameshnium/ITMS-Integrated-Transport-Measurement-System/blob/main/docs/source/probes/cryo_probe.md)** | Liquid Nitrogen (`80 – 350 K`) | Pyroelectric Current (fA), Poling (`10 kV`), P–E Loops, High-R I–V / R–T, Dielectric | **Operational** |
| **[Multifunctional PPMS Probe](https://github.com/prathameshnium/ITMS-Integrated-Transport-Measurement-System/blob/main/docs/source/probes/ppms_insert.md)** | QD PPMS (`10 – 370 K`, `9 T / 14 T`) | Dielectric (`20 Hz – 2 MHz`), Magnetodielectric, Photo-dielectric (`650 nm`), Transport (`≤ 12 × 12 mm`) | **Operational** |
| **[Upgraded LN₂ Probe (Probe 3)](https://github.com/prathameshnium/ITMS-Integrated-Transport-Measurement-System/blob/main/docs/source/probes/cryo_probe2.md)** | Liquid Nitrogen | Next-generation LN₂ insert (improved over current LN₂ probe) | **Planned** |

---

## 4. Acknowledgements
We acknowledge the financial support provided under the **SERB-CRG project grant No. CRG/2022/005676** from the **Anusandhan National Research Foundation (ANRF)**, a statutory body of the Department of Science and Technology (DST), Government of India.

## 5. Legal & Licensing

### Intellectual Property
**Copyright © 2026 UGC-DAE Consortium for Scientific Research, Mumbai Centre.**

The documentation in this repository is licensed under [Creative Commons Attribution-NonCommercial-NoDerivatives 4.0 International (CC BY-NC-ND 4.0)](https://github.com/prathameshnium/ITMS-Integrated-Transport-Measurement-System/blob/main/LICENCE).

**Proprietary Notice:** This repository contains a **system description** only. Design files and all proprietary institutional files remain the intellectual property of **UGC-DAE CSR, Mumbai Centre**. The content is strictly limited to academic validation metrics and standard operating procedures for open research. No restricted, classified, or export-controlled technical data is hosted here.

### Disclaimer
This project is not affiliated with, endorsed by, or connected to Quantum Design Inc. "PPMS" is a trademark of Quantum Design. The ITMS Multifunctional PPMS Probe is a custom accessory designed to operate with standard equipment.

### Cite this Repository
If you refer to this system or its documentation in your research, please cite:

```bibtex
@misc{Mukherjee_ITMS_2026,
  author       = {Mukherjee, Sudip and Deshmukh, Prathamesh and Mukherjee, Swastika and Kashyap, Srishti},
  title        = {{Integrated Transport Measurement System (Supplementary Material)}},
  year         = {2026},
  publisher    = {GitHub},
  howpublished = {\url{https://github.com/prathameshnium/ITMS-Integrated-Transport-Measurement-System}}
}
```

**Instrument Manuals:** Reference manuals for the instruments used with ITMS are listed in [Instrument Manuals](https://github.com/prathameshnium/ITMS-Integrated-Transport-Measurement-System/blob/main/docs/source/instrument_manuals.md).

**Research Impact:** Papers and presentations connected to ITMS are listed in [Research Impact](https://github.com/prathameshnium/ITMS-Integrated-Transport-Measurement-System/blob/main/docs/source/research_impact.md).

**Contact:** For technical inquiries, please create an [Issue](https://github.com/prathameshnium/ITMS-Integrated-Transport-Measurement-System/issues) in this repository.

---

<sub>**Keywords:** Integrated Transport Measurement System · ITMS · cryogenic measurement platform · electrical transport · ultra-low resistance · delta mode · AC resistance · high impedance · electrometry · pyroelectric current · ferroelectric · P-E loops · high-voltage poling · photo-dielectric · broadband dielectric spectroscopy · broadband impedance spectroscopy · magnetodielectric · Keithley 2400 · Keithley 6221 · Keithley 2182 · Keithley 6517B · Keysight E4980A · Lake Shore 350 · Lake Shore 340 · SR830 lock-in · SRS PS365 · Radiant Multiferroic II · Novocontrol Alpha-AN · Quantum Design PPMS · CCR · liquid nitrogen cryostat · condensed matter physics · materials characterisation · UGC-DAE CSR Mumbai · PICA</sub>
