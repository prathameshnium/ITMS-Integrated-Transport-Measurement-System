# Integrated Transport Measurement System (Supplementary Material)

**Modular cryogenic measurement platform for electrical transport, pyroelectric, and broadband dielectric / magnetodielectric characterisation** (LN₂ 77–320 K and QD PPMS 5–380 K, up to 14 T) at UGC-DAE CSR, Mumbai Centre.

**Documentation:** [GitHub Pages](https://prathameshnium.github.io/ITMS-Integrated-Transport-Measurement-System/) · [Read the Docs](https://itms-integrated-transport-measurement-system.readthedocs.io/en/latest/) · **Control Software:** [PICA Suite](https://github.com/prathameshnium/PICA-Python-Instrument-Control-and-Automation)

![Project Inception](https://img.shields.io/badge/Project_Inception-June_2022-blue?style=flat-square)
![Project Age](https://img.shields.io/badge/Project_Age-4%2B_Years-success?style=flat-square)
![Status](https://img.shields.io/badge/Status-Operational-brightgreen?style=flat-square)
[![Software](https://img.shields.io/badge/Software-PICA_Suite-blue?style=flat-square)](https://github.com/prathameshnium/PICA-Python-Instrument-Control-and-Automation)
[![Docs Build](https://github.com/prathameshnium/ITMS-Integrated-Transport-Measurement-System/actions/workflows/sphinx-build.yml/badge.svg)](https://github.com/prathameshnium/ITMS-Integrated-Transport-Measurement-System/actions/workflows/sphinx-build.yml)
[![Link Check](https://github.com/prathameshnium/ITMS-Integrated-Transport-Measurement-System/actions/workflows/link-check.yml/badge.svg)](https://github.com/prathameshnium/ITMS-Integrated-Transport-Measurement-System/actions/workflows/link-check.yml)
[![Read the Docs](https://img.shields.io/readthedocs/itms-integrated-transport-measurement-system/latest?style=flat-square&logo=readthedocs&logoColor=white)](https://itms-integrated-transport-measurement-system.readthedocs.io/en/latest/)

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
The hardware comprises **two operational** measurement inserts (probes) optimised for **Liquid Nitrogen (77 K – 320 K)** and **Quantum Design PPMS (5 K – 380 K, up to 14 T)** environments, with a **third insert planned**. Temperature control and sensing are supported via Lake Shore 350/340 controllers and the PPMS platform.

### Measurement Modes
1.  **Ultra-Low Resistance:** 4-Wire Delta Mode using **Keithley 6221 / 2182** (`10 nΩ – 100 MΩ`, cancelling thermal EMFs).
2.  **High Impedance / Electrometry:** High-resistance transport using **Keithley 6517B** (`1 Ω – 10 PΩ`; combined system resistance range `10⁻⁸ – 10¹⁶ Ω`).
3.  **Dielectric and Magnetodielectric Spectroscopy:** Frequency-dependent profiling using **Keysight E4980A** (`20 Hz – 2 MHz`).
4.  **Pyroelectric Characterisation:** Spontaneous polarisation and pyroelectric current measurement using **Keithley 6517B** (`10⁻¹⁵ A` resolution).

## 3. Measurement Inserts
The system uses the following measurement inserts (probes):

| Component Name | Environment | Primary Application | Status |
| :--- | :--- | :--- | :--- |
| **[Cryogenic Insert](https://github.com/prathameshnium/ITMS-Integrated-Transport-Measurement-System/blob/main/docs/source/probes/cryo_probe.md)** | Liquid Nitrogen (77 K – 320 K) | Low-Noise Transport, Pyroelectric Current | **Operational** |
| **[PPMS Interface](https://github.com/prathameshnium/ITMS-Integrated-Transport-Measurement-System/blob/main/docs/source/probes/ppms_insert.md)** | QD PPMS (5 K – 380 K, 14 T) | Magnetodielectric, Hall Effect | **Operational** |
| **[Probe 3](https://github.com/prathameshnium/ITMS-Integrated-Transport-Measurement-System/blob/main/docs/source/probes/cryo_probe2.md)** | *Planned* | *Planned* | **Planned** |

---

## 4. Acknowledgements
We acknowledge the financial support provided under the **SERB-CRG project grant No. CRG/2022/005676** from the **Anusandhan National Research Foundation (ANRF)**, a statutory body of the Department of Science and Technology (DST), Government of India.

## 5. Legal & Licensing

### Intellectual Property
**Copyright © 2026 UGC-DAE Consortium for Scientific Research, Mumbai Centre.**

The documentation in this repository is licensed under [Creative Commons Attribution-NonCommercial-NoDerivatives 4.0 International (CC BY-NC-ND 4.0)](https://github.com/prathameshnium/ITMS-Integrated-Transport-Measurement-System/blob/main/LICENCE).

**Proprietary Notice:** This repository contains a **system description** only. Design files and all proprietary institutional files remain the intellectual property of **UGC-DAE CSR, Mumbai Centre**. The content is strictly limited to academic validation metrics and standard operating procedures for open research. No restricted, classified, or export-controlled technical data is hosted here.

### Disclaimer
This project is not affiliated with, endorsed by, or connected to Quantum Design Inc. "PPMS" is a trademark of Quantum Design. The ITMS PPMS Interface Component is a custom accessory designed to operate with standard equipment.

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

<sub>**Keywords:** Integrated Transport Measurement System · ITMS · cryogenic measurement platform · electrical transport · ultra-low resistance · delta mode · high impedance · electrometry · pyroelectric current · broadband dielectric spectroscopy · magnetodielectric · Hall effect · Keithley 6221 · Keithley 2182 · Keithley 6517B · Keysight E4980A · Lake Shore 350 · Lake Shore 340 · Quantum Design PPMS · liquid nitrogen cryostat · condensed matter physics · materials characterisation · UGC-DAE CSR Mumbai · PICA</sub>
