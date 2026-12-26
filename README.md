# Barış Kurt (`Vernichter00`)

**Aerospace Engineering Undergraduate | Structural FEA, CFD/FSI & Propulsion Enthusiast (Samsun University)**

I focus on structural sizing, finite element verification, fluid–structure interaction (FSI), and reproducible engineering automation for fixed-wing UAV/RC airframes and aerospace systems. My workflow anchors every ANSYS Mechanical and Fluent simulation against closed-form analytical models in MATLAB and Python—verifying mesh convergence, load paths, adhesive bond lines, and aeroelastic margins before manufacturing.

---

## Technical Competencies

| Domain | Tools & Methods |
| :--- | :--- |
| **Structural FEA & Multiphysics** | ANSYS Mechanical (Static Structural, Free-Free Modal, Bond-Line Contact, 6-DOF Inertia Relief), ANSYS Fluent (3D k-ω SST, One-Way & Coupled FSI) |
| **CAD & Mechanical Design** | SolidWorks, Autodesk Inventor, Autodesk Fusion |
| **Scientific Computing & Automation** | MATLAB (Composite Beam & Torsion Verification, App Designer GUIs), Python (NumPy, Matplotlib, OpenPyXL, Nodal Post-Processing & Batch Automation) |
| **Aerospace & Propulsion** | OpenRocket, Schrenk Spanwise Lift & V-n Flight Envelope Modeling, NACA 4-Digit Airfoil Generation |
| **Engineering Workflow & DevOps** | Git, GitHub Actions, Automated Verification Pipelines, Technical Documentation |

---

## Featured Engineering Work

### [Fixed-Wing RC Aircraft Structural Sizing, FEA & Coupled CFD–FSI Verification](https://github.com/Vernichter00/rc-aircraft-structural-analysis)
*End-to-end structural qualification of a 2.0 kg MTOW composite-foam-plywood fixed-wing RC aircraft (`b = 1300 mm`, `NACA 0015`, `+6.0g / -3.0g` maneuver & `3.0g` landing envelope).*

- **Analytical–FEA Verification & Mesh Convergence**: Benchmarked Euler–Bernoulli + Steiner composite beam models against 3-level ANSYS Mechanical meshes (up to 286k nodes), achieving **1.12% deflection agreement** and **< 0.032% fine-mesh convergence**.
- **FEA-Driven Design Revisions**: Upgraded a nose landing gear spreader plate from `3 mm` to `4 mm` (`+2.02 g` mass penalty), reducing peak XPS foam compression by **38.8%** and raising the reserve factor from **RF = 1.16 to 1.89**; added `15°` hinge-strip chamfers cutting peak bond-line compression by **23.4%**.
- **Coupled CFD–FSI & Modal Clearance**: Executed a 2-iteration Fluent 3D k-ω SST → Mechanical FSI loop with **6-DOF Inertia Relief** (residual reaction `< 1.02 × 10⁻⁴ N`, `+0.459°` effective aeroelastic twist, `24.06 mm` deflection at `+6.0g`) and verified free-free elastic modes (`13.63 Hz` / `16.31 Hz`) well clear of `~157 Hz` propulsion excitation.
- **Reproducible Tooling**: Built an interactive MATLAB flight-envelope/Schrenk/NACA/CG GUI and pure-SI Python fastener-sizing & post-processing utilities.

<!-- Upcoming Pinned Repositories (uncomment once published)
### [Rocketry Trajectory & Propulsion Studies (OpenRocket / Python)](https://github.com/Vernichter00/<repo-name>)
*Staging, static stability margin, and motor-burn trade studies.*

### [Subsonic Aerodynamics & CFD Benchmarks](https://github.com/Vernichter00/<repo-name>)
*3D wing turbulence modeling, boundary-layer y+ verification, and airfoil polar comparisons.*
-->

---

## Contact

- **GitHub**: [github.com/Vernichter00](https://github.com/Vernichter00)
- **LinkedIn**: [linkedin.com/in/bariskurt-aero](https://www.linkedin.com/in/bariskurt-aero/)
- **Email**: [bariskurt397@gmail.com](mailto:bariskurt397@gmail.com)
- **Location**: Samsun, Türkiye
