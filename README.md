<div align="center">

<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=0:0a0f2e,50:0d3b6e,100:1a6bb5&height=200&section=header&text=Uzair's%20Engineering%20Portfolio&fontSize=42&fontColor=ffffff&fontAlignY=38&desc=Aerospace%20Engineering%20%7C%20Orbital%20Mechanics%20%7C%20ML%20%7C%20CFD&descSize=16&descAlignY=60&animation=fadeIn" />

[![GitHub Profile](https://img.shields.io/badge/GitHub_Profile-Uzair7733-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Uzair7733)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Uzair_Ahmed-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/uzahase/)
[![Email](https://img.shields.io/badge/Email-uzair.aviation@gmail.com-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:uzair.aviation@gmail.com)

</div>

---

> This repository is a curated collection of my aerospace engineering projects, coursework, and research. Browse by category below.

---

## 🛸 Projects Index

| # | Project | Tools | Category | Status |
|---|---------|-------|----------|--------|
| 1 | [🧠 Target Detection via CNN](#-target-detection-via-cnn) | Python, TensorFlow | Machine Learning | ✅ Complete |
| 2 | [🪐 Hohmann Transfer Simulator](#-hohmann-transfer-simulator) | Python, MATLAB | Orbital Mechanics | ✅ Complete |
| 3 | [🚀 Rocket Design & Trajectory Opt.](#-rocket-design--trajectory-optimization) | MATLAB | Astrodynamics | ✅ Complete |
| 4 | [🛰 Lunar LinkNet.4 Constellation](#-lunar-linknet4-constellation) | STK/Astrogator | Orbital Mechanics | ✅ Complete |
| 5 | [✈️ Dynamic Stall — NACA 2412](#%EF%B8%8F-dynamic-stall--naca-2412-airfoil) | Ansys Fluent | CFD | ✅ Complete |
| 6 | [🏎 F1 AR Helmet Display System](#-f1-ar-helmet-display-system) | SE Lifecycle | Systems Engineering | ✅ Complete |
| 7 | [🔭 3U CubeSat Feasibility Study](#-3u-cubesat-feasibility-study) | Research | Space Systems | ✅ Complete |

---

## 🧠 Target Detection via CNN
**Course:** Major Thesis · B.Tech Aerospace Engineering, UPES

| Attribute | Detail |
|---|---|
| **Objective** | Real-time detection of birds and drone prototypes using CNN |
| **Accuracy** | 80% on test dataset |
| **Tools** | Python, TensorFlow, Google Colab, PyCharm |
| **Award** | 🏆 Runner-Up — Best Thesis & Simulation Capstone Exhibition |

**Key Work:**
- Built and trained a convolutional neural network from scratch on custom-collected datasets
- Preprocessed multi-class image datasets for bird species and drone archetypes
- Optimized training pipeline on Google Colab with GPU acceleration
- Evaluated model using precision, recall, and confusion matrix analysis

---

## 🪐 Hohmann Transfer Simulator
**Course:** Orbital Mechanics · UPES

| Attribute | Detail |
|---|---|
| **Objective** | Simulate interplanetary Hohmann transfers in the Solar System |
| **Tools** | Python, Matplotlib, NumPy |
| **Output** | ΔV budgets, transfer times, fuel consumption, trajectory plots |

**Key Work:**
- Modeled Keplerian two-body dynamics for any planet pair in the Solar System
- Computed ΔV at both departure and insertion burns using vis-viva equation
- Visualized transfer ellipses, parking orbits, and arrival orbits in 2D
- Parameterized for multiple planetary combinations from a single script

---

## 🚀 Rocket Design & Trajectory Optimization
**Course:** MECH 519 — Aerospace Trajectory and Performance · Colorado State University

| Attribute | Detail |
|---|---|
| **Objective** | Design a custom rocket and optimize trajectories for two orbital missions |
| **Tools** | MATLAB, Orbital Mechanics, Systems Design |
| **Missions** | Geostationary Transfer Orbit (GTO) · Sun-Synchronous Orbit (SSO) |

**Key Work:**
- Designed rocket from scratch including propulsion, staging, and structural sizing
- Developed trajectory models using rocket equation and staging analysis
- Authored a complete user guide manual documenting design decisions and methods
- Applied performance analysis to maximize payload fraction for each orbit

---

## 🛰 Lunar LinkNet.4 Constellation
**Course:** MECH 518 — Orbital Mechanics · Colorado State University

| Attribute | Detail |
|---|---|
| **Objective** | Design and simulate a 4-satellite lunar communications relay constellation |
| **Tools** | STK/Astrogator, Orbital Mechanics, Mission Design |
| **Final Orbit** | 300 km circular polar lunar orbit · 90° true anomaly spacing |
| **Total ΔV** | ~4,569 m/s (upper stage + 4 × 101.3 m/s per satellite) |
| **Mission Duration** | ~6.9 days from launch to full constellation deployment |

**Mission Profile:**
- Launch from Cape Canaveral into 298 km circular parking orbit (27.9° inclination)
- Trans-Lunar Injection (TLI) burn → 2-day coast to the Moon
- Lunar Orbit Insertion (LOI) into 300 × 341 km delivery orbit at ~91.8° inclination
- Sequential deployment of Lunar Link 1–4 using phasing orbits (1, 16, 32, 48 revolutions)
- Each satellite performs a ~101.3 m/s finite burn (398 s, 500 N, Isp = 300 s) to circularize

**Constellation Design:**
```
Lunar Link 1  →  1  phasing orbit  →  TA = 90°
Lunar Link 2  →  16 phasing orbits →  TA = 180°
Lunar Link 3  →  32 phasing orbits →  TA = 270°
Lunar Link 4  →  48 phasing orbits →  TA = 360°
```

**Business Case:** Designed as "Lunar Wi-Fi v0.1" — shared relay infrastructure for far-side landers, south-pole missions, and commercial CubeSats paying for bandwidth rather than flying dedicated relay hardware.

---

## ✈️ Dynamic Stall — NACA 2412 Airfoil
**Course:** Computational Methods · Colorado State University

| Attribute | Detail |
|---|---|
| **Objective** | CFD analysis of dynamic stall on NACA 2412 at multiple angles of attack |
| **Tools** | Ansys Fluent 2023 R2, RANS k-ω SST turbulence model |
| **AoA Range** | 0°, 8°, 14°, 20° (pre-stall through deep stall) |

**Key Work:**
- Set up structured mesh around NACA 2412 profile in Ansys Fluent
- Simulated pressure contours and turbulence intensity fields at each AoA
- Generated lift and drag coefficient curves and identified stall onset
- Validated results against published NACA experimental data

---

## 🏎 F1 AR Helmet Display System
**Course:** MECH 518 — Systems Engineering · Colorado State University

| Attribute | Detail |
|---|---|
| **Objective** | Design an AR display system integrated into an F1 racing helmet |
| **Methodology** | Full Systems Engineering lifecycle (SE Lifecycle) |
| **Display Tech** | Transparent OLED visor overlay |

**Systems Engineering Deliverables:**
- Stakeholder analysis: drivers, race engineers, FIA regulatory requirements
- Operational concept and ConOps definition
- Functional decomposition: Sensor & Tracking, Data Processing, Communication, Display subsystems
- Requirements derivation and verification planning
- Risk identification and mitigation strategies
- Integration and evaluation plan within the F1 operating environment

---

## 🔭 3U CubeSat Feasibility Study
**Organization:** Valles Marineris Int. Pvt. Ltd. · Research Internship · Jun–Jul 2022

| Attribute | Detail |
|---|---|
| **Objective** | Assess off-the-shelf components for a 3U multispectral imaging CubeSat |
| **Form Factor** | 3U (30 × 10 × 10 cm) |
| **Payload** | Multispectral imaging camera |
| **Outcome** | Demonstrated cost savings vs. custom-built satellite approach |

---

## 🎓 Education

| Degree | Institution | Period | GPA |
|---|---|---|---|
| **MEng — Aerospace Engineering** | Colorado State University | Jan 2025 – Jan 2027 | 3.55 |
| **BTech — Aerospace Engineering** | UPES, India | Aug 2018 – May 2023 | 3.0 |

---

## 💼 Professional Experience

### Technical Author — Airbus A220 · Capgemini · Nov 2023 – Nov 2024
- Served as Technical Author and Quality Reviewer for A220 aircraft maintenance manuals
- Maintained **97%+ accuracy** across AMP, IPDP, SRP, and CMM documentation
- Contributed to automation pipeline improvement for IPDP manual error detection
- Worked within Airbus and Bombardier authoring toolchains (ArboText, SAP, Adobe Acrobat)

### Research Intern · Valles Marineris Int. Pvt. Ltd. · Jun 2022 – Jul 2022
- Investigated off-the-shelf component options for a 3U multispectral CubeSat mission
- Demonstrated significant cost reduction compared to custom-built satellite alternatives

---

## 🛠 Technical Skills

**Programming:** Python · MATLAB · C  
**ML & Data:** TensorFlow · Jupyter · Google Colab · NumPy  
**Aerospace & Simulation:** Ansys Fluent · GMAT · STK/Astrogator · CFD · FEA  
**Documentation:** ArboText · SAP · Adobe Acrobat · LaTeX  
**Standards:** AS9100 · ISO · Publication Guidelines  

---

<div align="center">
<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=0:1a6bb5,50:0d3b6e,100:0a0f2e&height=100&section=footer"/>
</div>
