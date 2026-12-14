# parametric-cae-thermal-opt

**Parametric CAD & Automated Structural / Thermal-Fluid (CHT) Optimization of Microchannel Cold Plates and Precision Brackets**
基于 Python 参数化建模（CadQuery）+ 自动化结构/热流仿真（PyMAPDL / FEniCSx & PyFluent / CFD）的微流道液冷板与精密支架优化。

## Project Overview

This repository implements an end-to-end automated mechanical design and multiphysics simulation pipeline:

1. **Engineering CAD & Tolerance Analysis (W1)**:
   - SolidWorks precision mounting bracket assembly + 2D GD&T drawings (`cad/solidworks/`)
   - 1D Worst-Case & RSS tolerance stack-up calculator (`tolerance_analysis/`)
   - `CadQuery` parametric microchannel cold plate & bracket DOE batch generator (`cad/cadquery/`)
2. **Automated Structural FEA & Lightweighting (W2)**:
   - ANSYS `PyMAPDL` batch static & modal DOE sweep with mesh independence check (`fea/pymapdl/`)
   - `PyMechanical` standardized simulation SOP template (`fea/pymechanical/`)
   - `FEniCSx` (`dolfinx`) open-source thermal-structural solver cross-verification (`fea/fenicsx_benchmark/`)
3. **Thermal-Fluid CFD & Cold Plate CHT Optimization (W3)**:
   - 2D channel flow + coupled energy equation numerical solver (`cfd/cfdpython_2d/`)
   - ANSYS `PyFluent` conjugate heat transfer (CHT) multi-flowrate / multi-topology DOE (`cfd/pyfluent_cht/`)
   - Automated Pareto trade-off analysis: Mass vs. Stress/Modal Frequency, Thermal Resistance ($R_{th}$) vs. Pump Power ($P_{pump}$) (`postprocessing/`)

## Repository Structure

```text
parametric-cae-thermal-opt/
├── cad/
│   ├── solidworks/          # Baseline 3D assemblies & 2D GD&T drawings
│   ├── cadquery/            # Parametric CAD & batch DOE STEP/STL generator
│   └── exported_step/       # Generated STEP/STL models
├── tolerance_analysis/      # 1D Worst-Case & RSS stack-up scripts & tables
├── fea/
│   ├── pymapdl/             # Automated static + modal FEA batch scripts
│   ├── pymechanical/        # Standardized SOP automation scripts
│   └── fenicsx_benchmark/   # Open-source FEA cross-check notebooks
├── cfd/
│   ├── cfdpython_2d/        # 2D channel flow + temperature field solver
│   └── pyfluent_cht/        # Liquid cold plate CHT batch simulation scripts
├── postprocessing/          # Pareto frontier, Rth & pressure drop analytics
├── data/                    # geometry_summary.csv, doe_results.csv, thermal_doe.csv
├── docs/
│   ├── figures/             # Contour plots, Pareto curves, drawing snapshots
│   └── reports/             # Technical engineering reports (PDF)
├── requirements.txt
└── README.md
```

## Quickstart

```bash
# Create dedicated conda environment (Day 3+)
conda create -n cae-opt python=3.11 -y
conda activate cae-opt
pip install -r requirements.txt
```

## Milestone Tracker

- [x] Day 1: Repository skeleton & environment setup
- [ ] Day 2: 2D GD&T drawings + 1D tolerance stack-up (Worst-Case & RSS)
- [ ] Day 3–4: `CadQuery` parametric microchannel cold plate & 10+ DOE batch STEP export
- [ ] Day 8–13: `PyMAPDL` / `PyMechanical` / `FEniCSx` structural DOE & lightweighting report
- [ ] Day 15–20: `CFDPython` + `PyFluent` CHT cold plate optimization & Portfolio 1 release
