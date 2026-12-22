# Ram Chandra Giri

**MSc Physics · Physics educator · Preparing for a PhD in Computational Physics & Nonlinear Dynamics** · Nepal
[Website](https://rcgiri-physics.github.io/) · [rcgiri.physics@gmail.com](mailto:rcgiri.physics@gmail.com) · [ORCID 0009-0008-7149-7938](https://orcid.org/0009-0008-7149-7938)

I model non-linear and chaotic systems with my own integrators, and I check every result against a conservation law or an independent reference. Each repository is written up like a lab entry: the system, the method, and the check used to trust it. Everything runs on an 8 GB, CPU-only laptop.

**Research interests:** Hamiltonian and dissipative chaos, symplectic integration, verification of scientific software.

**Working toward:** lattice normal modes and eigenvalue problems (1D lattice started Nov 2026) → compiled acceleration (Numba, C++) → PDEs and lattice systems → multi-core parameter sweeps.

---

## Research software and data

### [physverify](https://github.com/rcgiri-physics/physverify)

[![PyPI](https://img.shields.io/pypi/v/physverify)](https://pypi.org/project/physverify/) [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.23534512.svg)](https://doi.org/10.5281/zenodo.23534512) [![Docs](https://img.shields.io/badge/docs-site-blue)](https://rcgiri-physics.github.io/physverify/)

Checks that a simulation solves the equations it claims, at the order of accuracy it claims, not just that it runs.

- Convergence order, conservation, manufactured solutions and Runge–Kutta coefficients. Runs from Python, the command line, pytest or GitHub Actions; needs only NumPy.
- Flagged 35 of 37 seeded bugs, with no false alarms (bugs and checks written by the same person, so this shows it works as designed).
- Used while testing public physics repositories: 74 defects reported to their authors in the first eight batches (to Oct 2026). physverify’s own checks found 14; the rest came from running or reading the code, or from references written for each repository ([breakdown](https://github.com/rcgiri-physics/physverify/blob/main/results/corpus/FINDINGS_BY_METHOD.md)).
- Works best for ODEs. A PASS means "these checks found nothing", not "proven correct".

### [runge-kutta-catalog](https://github.com/rcgiri-physics/runge-kutta-catalog)

[![Release](https://img.shields.io/github/v/release/rcgiri-physics/runge-kutta-catalog)](https://github.com/rcgiri-physics/runge-kutta-catalog/releases) [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24412889.svg)](https://doi.org/10.5281/zenodo.24412889) [![verify](https://github.com/rcgiri-physics/runge-kutta-catalog/actions/workflows/verify.yml/badge.svg?branch=main)](https://github.com/rcgiri-physics/runge-kutta-catalog/actions/workflows/verify.yml)

Over 800 Runge–Kutta Butcher tableaux from 34 open-source libraries, each checked against the order conditions, with the most used methods compared with their first published source.

- Errors found are listed in [ERRATA.md](https://github.com/rcgiri-physics/runge-kutta-catalog/blob/main/ERRATA.md); tables with defects not yet confirmed by maintainers are held back.
- The libraries were chosen by availability, so the counts are not an error rate for numerical software.

## Experiments

Every push to these repositories runs physverify in GitHub Actions; the badges show the latest result.

| Project | Method | Check used to trust it | CI |
| :--- | :--- | :--- | :--- |
| [3-Body Laboratory](https://github.com/rcgiri-physics/three-body-simulation) | Symplectic Velocity-Verlet; Sun-Earth-Jupiter over 12 years | Order 2.00; momentum and angular momentum conserved to ~10⁻¹⁵; relative energy error 6.4×10⁻⁹; ejection threshold δ ≈ 0.5 | [![physverify](https://github.com/rcgiri-physics/three-body-simulation/actions/workflows/physverify.yml/badge.svg?branch=main)](https://github.com/rcgiri-physics/three-body-simulation/actions/workflows/physverify.yml) |
| [Lorenz Attractor](https://github.com/rcgiri-physics/lorenz-attractor-simulation) | Adaptive RK4; bifurcation sweep over ρ | Phase-space contraction −(σ+1+β); Lyapunov sum = trace; λ_max > 0 from twin trajectories | [![physverify](https://github.com/rcgiri-physics/lorenz-attractor-simulation/actions/workflows/physverify.yml/badge.svg?branch=main)](https://github.com/rcgiri-physics/lorenz-attractor-simulation/actions/workflows/physverify.yml) |
| [Double Pendulum](https://github.com/rcgiri-physics/double-pendulum-simulation) | Euler-Lagrange in (θ₁, θ₂); Poincaré sections | Energy drift 7.8×10⁻¹² over 30 s | [![physverify](https://github.com/rcgiri-physics/double-pendulum-simulation/actions/workflows/physverify.yml/badge.svg?branch=main)](https://github.com/rcgiri-physics/double-pendulum-simulation/actions/workflows/physverify.yml) |
| [Driven LCR Circuit](https://github.com/rcgiri-physics/LCR-Circuit-Modernization) | 2023 MSc dissertation (Fortran 90) rebuilt in vectorised Python | RK4 vs exact solution, 9.9×10⁻⁸; matches legacy Fortran output | [![physverify](https://github.com/rcgiri-physics/LCR-Circuit-Modernization/actions/workflows/physverify.yml/badge.svg?branch=main)](https://github.com/rcgiri-physics/LCR-Circuit-Modernization/actions/workflows/physverify.yml) |
| [Projectile](https://github.com/rcgiri-physics/projectile-simulation) | Vacuum to linear + quadratic drag; fixed vs adaptive steps | Exact solutions: Euler order 1.00, RK4 order 3.97–4.04 | [![physverify](https://github.com/rcgiri-physics/projectile-simulation/actions/workflows/physverify.yml/badge.svg?branch=main)](https://github.com/rcgiri-physics/projectile-simulation/actions/workflows/physverify.yml) |

For Lorenz and the double pendulum, CI checks the equations of motion with physverify's own RK4; their adaptive solvers are not order-checked (the double pendulum's is checked through its energy benchmark).

## Applied work and open source

- **[MCQplex](https://mcqplex.com)**: adaptive NEB exam prep for low-end Android and patchy networks, with teacher analytics and practice duels.
- **Routine & Substitution Planner**: offline-first school timetable with a tiered teacher-substitution engine.
- **Open curricula** (drafts; current status in each repository): [git-for-schools](https://github.com/rcgiri-physics/git-for-schools) (offline-first Git, Grades 8–12) · [data-science-nepal](https://github.com/rcgiri-physics/data-science-nepal) (bilingual, Nepali datasets).
- **Utilities**: [llm-free-cascade](https://github.com/rcgiri-physics/llm-free-cascade) (free-tier LLM fallback) · [pdf-render-pool](https://github.com/rcgiri-physics/pdf-render-pool) (Puppeteer HTML→PDF pool) · [mongo-job-lock](https://github.com/rcgiri-physics/mongo-job-lock) (run a clustered cron job once).

## Timeline

| When | Work |
| :--- | :--- |
| 2023 | MSc dissertation: driven LCR circuits, Fortran 90 |
| Jan–May 2026 | Projectile, LCR modernisation, 3-body, double pendulum, Lorenz |
| Jun–Sep 2026 | MCQplex, routine planner, open-source utilities |
| Oct 2026 | physverify first released |
| Nov 2026 | runge-kutta-catalog first released; 1D lattice started |
