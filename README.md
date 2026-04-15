# Prototype Body CFD Optimization
### Shell Eco-Marathon Aerodynamic Design Study

Iterative aerodynamic optimization of a prototype vehicle body through CFD simulation using ANSYS Fluent. Three geometry variants were developed and analyzed, reducing the drag coefficient by 18% and frontal projected area by 29% from the initial design.

> This was an independent design study conducted as part of the aerodynamics development process for the Mavera Technology Team. The design did not proceed to competition — it served as a research and methodology foundation for the team.

---

## Results Summary

| Variant | Cd | Cl | Drag Force (N) | Lift Force (N) | Frontal Area (m²) |
|---------|----|----|----------------|----------------|-------------------|
| V1 | 0.1201 | -0.7007 | 0.754 | -4.401 | 0.2093 |
| V2 | 0.1298 | -0.7371 | 0.598 | -3.394 | 0.1534 |
| V3 | **0.0986** | -0.6837 | 0.441 | -3.060 | **0.1491** |

**V1 → V3 improvement:**
- Cd: 0.1201 → 0.0986 **(↓18%)**
- Frontal projected area: 0.2093 → 0.1491 m² **(↓29%)**

---

## Geometry Variants

### V1 — Initial Design
Baseline geometry. Elongated teardrop profile with pointed tail. Cd = 0.120, frontal area = 0.209 m².

### V2 — Revised Geometry
Modified upper profile and cross-section shape. Frontal area reduced significantly (↓27%), but Cd slightly increased due to less favorable pressure recovery at the tail.

### V3 — Final Optimized Design
Revised tail geometry and body contour to improve pressure recovery and reduce separation. Best overall aerodynamic performance: Cd = 0.098, frontal area = 0.149 m².

---

## Methodology

### 1. Geometry Design
- CAD modeled in **Fusion 360**
- Geometry repair and wind tunnel construction in **ANSYS SpaceClaim**
- Symmetry plane applied (half-model analysis to reduce computational load)

### 2. Wind Tunnel Setup
Virtual wind tunnel dimensions defined relative to vehicle body length:
- Front: 4× body length
- Rear: 6× body length
- Top: 3× body height
- Sides: 2× body width

### 3. Mesh
- Tool: **ANSYS Fluent Meshing** (watertight geometry workflow)
- Local sizing: Body of Influence (BOI) around vehicle, face sizing on body surface
- Boundary layers: **Last Aspect Ratio** inflation method
- Quality targets: Skewness < 0.50, Orthogonal Quality > 0.70

### 4. Fluent Setup
- Solver: Pressure-based, steady-state
- Turbulence model: **k-ω SST**
- Boundary conditions:
  - Inlet: velocity inlet
  - Outlet: pressure outlet
  - Ground: moving wall (relative to vehicle velocity)
  - Sides/top: symmetry
  - Vehicle surface: no-slip wall
- Convergence: residuals monitored alongside Cd monitor

### 5. Post-processing
- Velocity contours (side view)
- Pressure distribution (surface)
- Streamlines / flow path visualization
- Force report: Cd, Cl, Fd, Fl extracted per variant

---

## Tools

| Tool | Purpose |
|------|---------|
| Fusion 360 | Surface and body geometry design |
| ANSYS SpaceClaim | Geometry repair, wind tunnel construction |
| ANSYS Fluent Meshing | Mesh generation |
| ANSYS Fluent | CFD solver, post-processing |

---

## Documentation

| File | Description |
|------|-------------|
| [`docs/prototype_results.pdf`](docs/prototype_results.pdf) | Geometry variants, CFD contours, and results comparison |
| [`docs/cfd_methodology.pdf`](docs/cfd_methodology.pdf) | Full CFD workflow: mesh setup, Fluent configuration, quality metrics |

---

## Context

This study was conducted during my role as **Aerodynamics Sub-team Mentor** at Mavera Technology Team (2024–2025), affiliated with Eskişehir Osmangazi University. The team competed at **Shell Eco-Marathon Europe 2025** (Poland), becoming the only Turkish team to pass technical inspections among 25 competing teams.

The prototype body designs in this repository were developed as an internal research effort. The workflow and methodology documented here were also used as training material for incoming team members.
