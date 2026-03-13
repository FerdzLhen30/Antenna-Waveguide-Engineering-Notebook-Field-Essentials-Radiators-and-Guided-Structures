# 📘 Antenna & Waveguide Engineering Notebook: Field Essentials, Radiators, and Guided Structures

This repository compiles a **two‑module** notebook on applied Electromagnetics.  
- **Module A** focuses on **practical antennas** (dipoles, patches, helical, horns/feeds and arrays), emphasizing radiation behavior, impedance/matching, and pattern interpretation.  
- **Module B** walks through **rectangular waveguide practice**, including dominant modes, cutoff, and the microwave bench components typically found in X‑band labs.

---

## 🧭 Contents
- #electromagnetic-foundations
- #module-a--antenna-systems--radiators
- #module-b--waveguide-fundamentals--bench-components
- #resources

---

## Electromagnetic Foundations
Modern antenna and waveguide work begins with **Maxwell’s equations** and their wave solutions in source‑free, low‑loss media:

- **Faraday’s law:** \(\nabla \times \mathbf{E} = -j\omega\mu\,\mathbf{H}\)  
- **Ampère–Maxwell:** \(\nabla \times \mathbf{H} = +j\omega\epsilon\,\mathbf{E}\)

Combining these yields the **vector Helmholtz equation**:
\[
\nabla^2 \mathbf{E} + k^2 \mathbf{E} = 0,\quad k=\omega\sqrt{\mu\epsilon}
\]

**Intrinsic impedance** of the medium, \(\eta=\sqrt{\mu/\epsilon}\), governs field ratios and matching. In free space, \(\eta_0 \approx 120\pi \approx 377~\Omega\). For efficient transfer:  

- **Antenna:** transforms a \(50~\Omega\) line to \(\eta_0\) (free‑space).  
- **Waveguide:** confines power to reduce spherical spreading and dielectric loss.

**Polarization** (linear, circular, elliptical) matters whenever link endpoints can rotate or misalign.

---

## Module A — Antenna Systems & Radiators

### A0. What “good” looks like (quick metrics)
- **Input match / \(S_{11}\):** typical target \(S_{11} < -10~\text{dB}\).  
- **VSWR:** ideal \(1{:}1\), acceptable \(\lesssim 2{:}1\).  
- **Directivity \(D\)** & **Gain \(G=\eta D\)**: focus and efficiency.  
- **Bandwidth:** frequency span for acceptable \(S_{11}\), pattern, and/or gain.  
- **Reciprocity:** TX/RX characteristics are identical for linear time‑invariant antennas.  
- **Regions:** Far‑field boundary \(R > \dfrac{2D^2}{\lambda}\) (with \(D\) as largest aperture).

---

### A1. Axial‑Mode Helical Antenna
![Axial-Mode Helical Antenna](Types_of_Antenna/Axial-Mode-Helical-Antenna.jpg)  
*Fig. A1 — Lab‑built axial‑mode helix over a truncated ground plane.*

**How it works.** A conductor wound as a helix can operate in **axial mode** when the helix circumference ≈ \(\lambda\). Radiation is **along the axis**, and the geometry naturally produces **circular polarization (CP)**.

**Pattern.** Directional main lobe on the helix axis. CP sense (RHCP/LHCP) depends on winding direction.  
![Helical pattern](Types_of_Antenna/Axial-Mode-Helical-Antenna-Propagation-Pattern2.jpg)  
*Fig. A2 — Representative axial‑mode pattern.*

**Where it’s used.** GNSS/GPS, satellite links, space telemetry, FPV drones—any case where orientation changes and CP helps maintain the link.

---

### A2. Microstrip Patch (Planar Radiator)
![Patch pair](Types_of_Antenna/Microstrip-Patch-Antennas-(Planund plane radiates via **fringing fields** at its edges. The substrate’s permittivity shortens the physical length.

**Pattern.** Semi‑directional into the **upper half‑space**; ground plane suppresses back radiation.  
![Patch pattern](Typestion-Pattern.jpg)  
*Fig. A4 — Typical patch pattern (broad beam).*

**Applications.** Integrated RF (BLE/Wi‑Fi/GNSS), phased arrays, low‑profile platforms.

---

### A3. Quarter‑Wave Monopole
![Monopole](Types_of_Antenna/Quarter-Wave-Monopole-Antenna.jpg)  
*Fig. A5 — \(\lambda/4\) radiator fed over a board ground.*

A single vertical arm over a **ground plane** (real or counterpoise). Via the **method of images**, it emulates a half‑wave dipole.

**Pattern.** Omnidirectional in azimuth; a null on the axis; **vertical polarization**.  
![Monopole pattern](Types_of_Antenna/Quarter-Wave-Monopole-Antenna-Propagation-Pattern.jpg)  
*Fig. A6 — Monopole azimuth omni with elevation shaping.*

---

### A4. Telescopic Monopole (Tunable)
![Telescopic](Types_of_Antenna/Telescopic-Monopole-Antenna.jpg)  
*Fig. A7 — Multi‑section \(\lambda/4\) radiator for tuning.*

Extend/retract sections to shift the **resonant length** (\(f\propto 1/L\)). If short, a base **loading coil** can restore resonance.

**Pattern.** As length increases (e.g., to \(5\lambda/8\)), elevation pattern **flattens** toward the horizon, boosting range.  
![Pattern](Types_of_Antenna/Quarter-Wave-Monopole-Antenna-Propagation-Pattern.jpg)  
*Fig. A8 — Elevation flattening concept.*

---

### A5. Dipoles (reference radiators)

#### A5.1 “Quarter‑wave” labeling vs. structure
![Dipole 1/4 λ (board label)](Types_of_Antenna/Dipole-Antenna-The-Balanced-Radiator1-4.jpg)  
*Fig. A9 — Board‑style “1/4 λ” note; balanced feed concept.*

**Dipole basics.** Two \(\lambda/4\) arms (\(\lambda/2\) total), **balanced feed**, no ground plane needed.  
![Pattern](Types_of_Antenna/Dipole-Antenna-The-Balanced-Radiator-1-4-Propagation-Pattern.jpg)  
*Fig. A10 — Classic toroidal pattern, nulls on the axis.*

#### A5.2 Half‑wave (\(\lambda/2\)) dipole
![Dipole 1/2 λ](Types_of_Antenna/Dipole-Antenna-The-Balanced-Radiator1-2.jpg)  
![Pattern](Types_of_Antenna/Dipole-Antenna-The-Balanced-Radiator-1-2-Propagation-Pattern.png)  
*Figs. A11–A12 — \(\lambda/2\) dipole & pattern; ~2.15 dBi reference gain, ~73 Ω input.*

#### A5.3 \(3/2\,\lambda\) dipole (harmonic)
![3/2 λ dipole](Types_of_Antenna/Dipole-Antenna-The-Balanced-Radiator3-2.jpg)  
![2D pattern](Types_of_Antenna/Dipole-Antenna-The-Balanced-Radiator-3-2-Propagation-Pattern.jpg)  
![3D pattern](Types_of_Antenna/Dipole-Antenna-The-Balanced-Radiator-1-2-Propagation-Pattern3d.jpg)  
*Figs. A13–A15 — Multi‑lobe behavior with higher peak gain in specific angles.*

---

### A6. Folded Dipoles & Variants
![Folded dipole](Types_of_Antenna/Folded-Dipole-Antenna.jpg)  
![Pattern](Types_of_Antenna/Folded-Dipole-Antenna-Radiation-Pattern.jpg)  
*Figs. A16–A17 — Folded dipole: ~4× impedance of straight dipole, broader bandwidth.*

**Detector variant.**  
![Detector folded dipole](Types_of_Antenna/Folded-Dipole-with-Detector.jpg)  
![Pattern](Types_of_Antenna/Folded-Dipole-Antenna-Radiation-Pattern.jpg)  
*Figs. A18–A19 — With a rectifying diode for **field‑strength sensing** (lab diagnostics).*

---

### A7. Feeds & Reflectors
**Dipole feed for paraboloid**  
![Feed dipole](Types_of_Antenna/Simple-Dipole-for-Paraboloid-Reflector.jpg)  
![With dish pattern](Types_of_Antenna/Simple-Dipole-for-Paraboloid-Reflector-Pattern.jpg)  
*Figs. A20–A21 — Alone: torus; at the dish focus: **narrow high‑gain pencil beam**.*

---

### A8. Two‑element Phased Arrays
**\(\lambda/4\) spacing**  
![Array 1/4 λ](Types_of_Antenna/Phased-Array-2-Element-1-4.jpg)  
![Pattern](Types_of_Antenna/Phased-Array-2-Element-1-4-Propagation-Pattern.jpg)  
*Figs. A22–A23 — Cardioid‑like directivity via constructive/destructive interference.*

**\(\lambda/2\) spacing**  
![Array 1/2 λ](Types_of_Antenna/Phased-Array-2-Element-1-2.jpg)  
![Pattern](Types_of_Antenna/Phased-Array-2-Element-1-2-Propagation-Pattern.jpg)  
*Figs. A24–A25 — Broadside bi‑directional lobes; narrower beam than a single dipole.*

---

### A9. Vertical Collinear Array (Omni with gain)
![Collinear](Types_of_Antenna/Combined-Collinear-Array.jpg)  
![Pattern](Types_of_Antenna/Combined-Collinear-Array-Pattern.png)  
*Figs. A26–A27 — Stacking compresses vertical beamwidth → **azimuth omni + horizon gain**.*

---

### A10. Broadside Multi‑Element Array
![Broadside 5‑el](Types_of_Antenna/Broadside-Array-.jpg)  
![Pattern](Types_of_Antenna/Broadside-Array-Pattern.jpg)  
*Figs. A28–A29 — In‑phase parallel elements; narrow main lobes perpendicular to the line.*

---

### A11. Log‑Periodic Dipole Array (LPDA)
![LPDA](Types_of_Antenna/Element-Yagi-Uda-Antenna-Folded-Dipole.jpg)  
![Pattern](Types_of_Antenna/3-Element-Yagi-Uda-Antenna-Folded-Dipole-Pattern.png)

**5‑element (simple dipole driven)**
![5‑el Yagi simple](Types_of_Antenna/5-Element-Yagi-Uda-Simple-Antenna.jpg)  
![Pattern](Types_of_Antenna/5-Element-Yagi-Uda-Simple-Antenna-Pattern.png)

**7‑element (simple dipole driven)**
![7‑el Yagi simple](Types_of_Antenna/7-Element-Yagi-Uda-Simple-Antenna.jpg)  
![Pattern](Types_of_Antenna/7-Element-Yagi-Uda-Simple-Antenna-Pattern.png)

*Figs. A32–A39 — Reflector + directors shape a **high front‑to‑back, narrow main lobe**. More directors → narrower beam and higher forward gain (with some side lobes).*

---

### A13. Rhombus (Traveling‑Wave) Antenna
![Rhombus](Types_of_Antenna/Rhombus-Antenna.jpg)  
![Pattern](Types_of_Antenna/Rhombus-Antenna-Pattern.gif)  
*Figs. A40–A41 — Long‑wire traveling wave; terminating resistor yields **unidirectional** beam.*

---

### A14. Loop Antenna (Magnetic Dipole)
![Loop](Types_of_Antenna/Loop-Antenna.jpg)  
![Pattern](Types_of_Antenna/Loop-Antenna-Pattern.jpg)  
*Figs. A42–A43 — Small loop couples to the **H‑field**; figure‑8 pattern with sharp nulls.*

---

### A15. Slot Antenna (Complementary Aperture)
![Slot](Types_of_Antenna/Slot-Antenna.jpg)  
![Pattern](Types_of_Antenna/Slot-Antenna-Pattern.png)  
*Figs. A44–A45 — Babinet complement to a dipole; similar torus but **orthogonal polarization**.*

---

### A16. Ground‑Plane (Monopole with Radials)
![GP](Types_of_Antenna/Ground-Plane-Antenna.jpg)  
![Pattern](Types_of_Antenna/Ground-Plane-Antenna-Pattern.png)  
*Figs. A46–A47 — Radials form a counterpoise; tilt can tune match ~\(50~\Omega\); azimuth omni.*

---

### A17. Lab Hardware & Sample Captures
**Typical instrumentation**
- Matching stub / tuner, RF detector, oscilloscope, signal generator, coax, masts.

**TX setup**  
![Stub](Types_of_Antenna/Matching-Stub-for-Antenna-Trainer.jpg)  
![TX mast](Types_of_Antenna/Transmitting-Mast.jpg)  
![TX setup](Types_of_Antenna/Transmitting-setup2.jpg)  
![TX setup](Types_of_Antenna/Transmitting-setup1.jpg)

**RX setup**  
![RX mast](Types_of_Antenna/Receiving-Mast.jpg)  
![Detector](Types_of_Antenna/RF-detector.jpg)  
![RX setup](Types_of_Antenna/Receiving-setup.jpg)

**Sample outputs**  
![Modulator](Types_of_Antenna/Antenna-Trainer-GenMod-Sample-Output.jpeg)  
![Detector](Types_of_Antenna/RF-Detector-Sample-Output.jpeg)  
![Scope 1](Types_of_Antenna/Oscilloscope-Sample-Output1.jpeg)  
![Scope 2](Types_of_Antenna/Oscilloscope-Sample-Output2.jpeg)

---

## Module B — Waveguide Fundamentals & Bench Components

### B1. Why waveguides?
A hollow metallic guide **confines fields**, supporting high power with low radiation loss. In rectangular guides, geometry \((a \times b)\) determines which frequencies **propagate**.

**Cutoff (rectangular guides).** For the dominant **TE\(_{10}\)** mode, \(\lambda_c=2a\) and \(f_c=c/\lambda_c\). Below \(f_c\), waves **do not** propagate (evanescent); above \(f_c\) they do.

**Modes.**  
- **TE:** no electric field component along the guide axis; **TE\(_{10}\)** is dominant.  
- **TM:** no magnetic field component along the axis.  
- **TEM:** cannot exist in a hollow single‑conductor guide (needs two conductors as in coax).

![TE/TM/TEM](Waveguide/TE-TM-TEM.png)  
*Fig. B1 — Mode sketches and constraints.*

---

### B2. Source & Modulation
- **Gunn oscillator** (~9–11 GHz, ~15 mW): DC → microwave source.  
- **PIN modulator:** on/off (or pulse) control; driven by **square‑wave** (e.g., 1 kHz).  
- **Supply** (~12 V): powers the source chain.

### B3. Power Conditioning & Frequency Readout
- **Variable attenuator** (0–20 dB) & **fixed attenuator** (e.g., 20 dB): protect downstream.  
- **Frequency meter** (8.2–12.4 GHz): cavity “dip” technique for precise \(f\).  
- **Isolator** (optional): enforces forward power; protects the Gunn diode from reflections.

### B4. Measurement Line & Matching
- **Slotted line** (8.2–12.4 GHz): probe samples standing waves → \(\lambda_g\), VSWR.  
- **Slide‑screw tuner:** local reactive match to minimize reflections.  
- **Crystal detector:** rectifies RF to LF voltage for meters/scopes.  
- **VSWR meter:** indicates match quality.

**Example benches**  
![PSU + meter](Waveguide/Power-Supply-and-Frequency-Generator.jpg)  
*Fig. B2 — Supply + frequency readout.*  

![TX bench](Waveguide/Waveguide-Setup1.jpg)  
*Fig. B3 — Transmit‑side hardware.*  

![Reflections](Waveguide/Waveguide-Setup2.jpg)  
*Fig. B4 — Reflection/match study with slotted line & tuner.*

---

## Resources
- 🔝 [Back to top](#📘-antenna--waveguide-engineering-notebook-field-essentials-radiators-and-guided-structures)  
- 📄 Antenna/Waveguide compiled sources (PDF):  
  `Sources/Sources-EM-Waveguide-Antenna-Compendium-Theory-Design-and-Pattern.pdf`
