# Rotational Compressible Boundary Layer

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.17870171.svg)](https://doi.org/10.5281/zenodo.17870171)

This repository collects **reference solutions and datasets** for **rotational, compressible boundary-layer flows**, intended for inflow generation, validation, and theoretical analysis.

---

## Repository Layout

At the top level you will find the **case directories**, grouped in two sets.

**Quasi-adiabatic sweep** — rotation rate varied at a quasi-adiabatic wall:

- `MR00/`, `MR02/`, `MR04/`, `MR06/`

**Cooled sweep** — isothermal wall, arranged as an L of two branches:

- rotation branch, `T_wall/T_r,0 = 0.5`: `MR00-T50/`, `MR02-T50/`, `MR04-T50/`, `MR06-T50/`
- thermal branch, `Ma_rot = 0.6`: `MR06-T60/`, `MR06-T70/`, `MR06-T80/`, `MR06-T90/`

where `MRxx` is the rotational Mach number, `Txx` the wall-to-recovery
temperature ratio `T_wall/T_r,0`.

Each directory is **self-contained**. The cooled cases carry the curves shown in
the figures of the accompanying paper, sampled exactly as plotted:

| folder | content |
|---|---|
| `*-wall-properties/` | transformed skin friction against `Re_theta_i`, with van Driest II and with the mapping-based formulation; Reynolds analogy factor `s = 2St/Cf` |
| `*-velocity-and-angle/` | mean in-plane velocity under the van Driest, Trettel–Larsson and Griffin transformations; mean-flow yaw angle at `x/delta_0 = 60` |
| `*-temperature-velocity/` | temperature–velocity relation, DNS together with the relations of Walz and of Zhang et al. |
| `*-rotated-Reynolds-stress-components/` | Reynolds stresses in the mean-aligned frame, Morkovin scaling, against `y_star` |

All profiles of the cooled cases are taken at the station `Re_tau = 450`, except
the yaw angle, which is read at the common station `x/delta_0 = 60` because it
depends on the distance from the inlet rather than on the local Reynolds number.

> 🔎 **Tip:** open any `MRxx/` directory and inspect the headers in the data files to see the exact column layout and units.

---

## Usage

The datasets are stored in simple, script-friendly formats and can be read from:

- **Python** (`numpy.loadtxt`, `pandas.read_csv`)
- **MATLAB/Octave** (`readmatrix`, `dlmread`)
- **Fortran/C++** using formatted/unformatted I/O

They are suitable for:

- inflow conditions in high-fidelity DNS/LES/WMLES,
- validation of compressible boundary-layer models,
- stability and transition studies,
- testing wall-transformation and compressibility models.

---

## Relation to URANOS

These boundary-layer datasets were generated for use with the **URANOS solver** for compressible wall-bounded flows.

Main solver repository:

👉 https://github.com/uranos-gpu/uranos-gpu

If you use these datasets with URANOS, please consider citing the URANOS CPC papers (see below).

---

## How to Cite

If this repository helps your research, please cite:

**Dataset DOI**

- Regazzo, De Vanna & Benini. *Rotational Compressible Boundary Layer Dataset.*  
  DOI: [10.5281/zenodo.17870171](https://doi.org/10.5281/zenodo.17870171) (concept DOI, always resolves to the latest version)

**URANOS solver**

- F. De Vanna et al., *Computer Physics Communications* (2023),  
  DOI: 10.1016/j.cpc.2023.108717  
- F. De Vanna et al., *Computer Physics Communications* (2024),  
  DOI: 10.1016/j.cpc.2024.109285

If you extend or redistribute the datasets, please reference this repository and the appropriate DOI.

---

## License

This project is released under the **MIT License**, a permissive open-source license allowing reuse, modification, and redistribution with attribution.

See the [`LICENSE`](./LICENSE) file for the full text.

---

## Contact & Contributions

Maintainers: **Francesco De Vanna**, **Stefano Regazzo**  
Affiliation: Department of Industrial Engineering (DII), University of Padova  
Email: `francesco.devanna@unipd.it`

Contributions, issues, and suggestions are welcome.  
Feel free to open an issue or pull request if you:

- identify inconsistencies in the datasets,
- want to add new Mach/Re/temperature regimes,
- have scripts or visualizations useful for other users.

---
