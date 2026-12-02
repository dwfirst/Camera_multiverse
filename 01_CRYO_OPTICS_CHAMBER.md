# 01 — Concentric Cryogenic Chamber Architecture

## 1. Spherical Geometry Rationale
A concentric spherical vessel (outer diameter ~1.2 m, core cavity ~0.18 m) provides:
* **Minimum Surface-to-Volume Ratio:** Reduces radiative heat leak from 300 K ambient data-center environments into the 77 K cryogenic zone `[COTS]`.
* **Equidistant Radial Time-of-Flight (ToF):** Any external particle or acoustic wavefront hits the outer veto shell at a uniform radial distance from the central core, enabling sub-nanosecond coincidence filtering via FPGA Time-to-Digital Converters (TDCs) `[COTS]`.

---

## 2. Five-Layer Structural Breakdown

### Layer 01 — Vacuum & Electromagnetic Shielding `[COTS]`
* **Outer Hull:** 6 mm carbon-fiber reinforced polymer (CFRP) shell over a 4 mm 316L stainless steel vacuum jacket (`< 10^-5 mbar` Multi-Layer Insulation / MLI).
* **Magnetic Liner:** Double-layer annealed **mu-metal** (1.5 mm) attenuating DC and low-frequency magnetic fields (`< 100 Hz`) from adjacent GPU power supplies by `> 60 dB`.

### Layer 02 — Active LN2 Veto Contour (77 K) `[COTS]`
* **Medium:** 140 liters of liquid nitrogen (`77.36 K` at 1 atm) circulating via closed-loop pulse-tube cryocooler (`~150 W` cooling capacity at 77 K).
* **Veto Sensors:** 64 Silicon Photomultipliers (**SiPMs**) optically coupled to wavelength-shifting (WLS) fibers submerged in the LN2/scintillator jacket.
* **Function:** Tags atmospheric muons (`~10,000 m^-2 min^-1` at sea level) and ambient gamma photons (`40K`, `232Th`, `238U`) with `> 99.4%` veto efficiency.

### Layer 03 — Acoustic & Dielectric Isolation Buffer `[PROTO]`
* **Problem:** Nucleate boiling in liquid nitrogen generates acoustic noise (`10 Hz – 50 kHz`) that induces microphonic false triggers in solid-state core detectors.
* **Solution:** Sub-cooling the inner LN2 boundary to `65–68 K` (below boiling point) combined with a 35 mm low-outgassing syntactic cryo-foam and quartz-fiber interferometric vibration sensors.

### Layer 04 — Sub-Cooled Readout Matrix `[PROTO]`
* **Interface:** Oxygen-free high-thermal-conductivity (OFHC) copper thermal bus anchored to a secondary 4 K / 20 K Gifford-McMahon stage (optional high-sensitivity mode) or stabilized 65 K bus.
* **Sensor Ring:** Array of 16 low-noise charge-sensitive preamplifiers (JFET/Cryo-CMOS) and optical fiber feedthroughs (`ODU Expanded Beam`) preventing conductive heat leaks.

### Layer 05 — Central Quantum & Recoil Core `[PROTO]` / `[CONCEPT]`
* **Target Mass:** Hybrid modular core (~2.5 kg) combining high-Z **CsI[Na] / Germanium** crystals (maximized cross-section for Coherent Elastic Neutrino-Nucleus Scattering, **CEvNS**) and an **NV-diamond** optical spin block (linked to `cryo_quantum_node`).
* **Suspension:** Kevlar/synthetic-sapphire tensioned radial filaments minimizing mechanical coupling (`Q-factor > 10^5`).
