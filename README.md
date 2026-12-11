# Paulo Ernesto Marchezi, PhD

### Materials Scientist | Scientific Computing | AI for Science

I am a materials scientist with a PhD in Physical Chemistry and international research experience at UNICAMP (Brazil), UC San Diego (USA), and Karlstad University (Sweden).

My work combines materials science, semiconductor physics, synchrotron characterization, scientific software development, and computational research.

## Scientific Software & Open-Source Projects

Maintainer of the following LNES–UNICAMP research software repositories.

| Project | Description |
|---|---|
| [GIWAXS Toolkit](https://github.com/LNES-Unicamp/giwaxs-toolkit) | Scientific Python package for automated GIWAXS processing, reciprocal-space analysis, HDF5 workflows, and interactive visualization. |
| [NEXAFS Toolkit](https://github.com/LNES-Unicamp/nexafs-toolkit) | Modular Python package for XAS/NEXAFS data processing, spectral normalization, and reproducible analysis. |

## Computational Portfolio

### Implemented scientific software

**[Automated XRD Analysis](https://github.com/pauloernestom/automated-xrd-analysis) — v0.2.0**

Python workflows for powder and thin-film diffraction analysis, multi-format experimental data import (including selected HDF5 and area-detector ASCII layouts), pseudo-Voigt peak fitting, Bragg d-spacing, Williamson–Hall size/strain analysis and CIF cell-parameter extraction. Includes synthetic benchmarks, regression tests and executable Jupyter notebooks. Experimental validation and advanced instrumental corrections remain ongoing.

**[Crystal Structure Engineering](https://github.com/pauloernestom/crystal-structure-engineering) — [v0.1.0 release](https://github.com/pauloernestom/crystal-structure-engineering/releases/tag/v0.1.0)**

ASE/pymatgen workflows for ideal cubic halide perovskites, supercells, vacancies, substitutions, interstitials, symmetry analysis and CIF export. Six local tests passed; both notebooks executed successfully. [GitHub Actions validation](https://github.com/pauloernestom/crystal-structure-engineering/actions/runs/48787463301) passed on Python 3.10 and 3.12. Models are idealized and unrelaxed; validation establishes software and geometric consistency, not energetic stability.

**[Perovskite DFT](https://github.com/pauloernestom/perovskite-dft) — v0.1.0**

ASE and Quantum ESPRESSO workflows for ideal cubic CsPbI₃, UPF pseudopotential provenance and checksum verification, plane-wave cutoff and k-point convergence studies, structural relaxation, SCF/NSCF calculations, band structure and density of states. Includes optional spin–orbit coupling configuration, output parsers, VS Code Jupyter notebooks and automated tests. [GitHub Actions validation](https://github.com/pauloernestom/perovskite-dft/actions/runs/48790677629) passed. Validation covers software workflows and synthetic fixtures; actual first-principles simulations and physical benchmarking remain pending.

**[Materials Molecular Dynamics](https://github.com/pauloernestom/materials-molecular-dynamics) — v0.1.0**

LAMMPS and ASE workflows for an argon-like Lennard-Jones reference system, NVE/NVT/NPT ensembles, unwrapped trajectory analysis, RDF, MSD, diffusion fitting and energy conservation diagnostics. Includes synthetic regression tests, VS Code notebooks and a separate actual LAMMPS integration benchmark. [CI verification](https://github.com/pauloernestom/materials-molecular-dynamics/actions/runs/48791401858) passed all three jobs: eight tests on each of Python 3.10 and 3.12, both notebooks on each environment, and actual LAMMPS NVE/NVT/NPT smoke simulations. The short NVE benchmark had a maximum energy deviation of 7.81 × 10⁻⁸ eV/atom. No production transport coefficients or perovskite force-field validation are claimed.

**[Materials Property ML](https://github.com/pauloernestom/materials-property-ml) — v0.1.1**

Composition-based experimental bandgap prediction using pymatgen, matminer MAGPIE descriptors, scikit-learn and PyTorch. Includes chemical-system grouped cross-validation, group-disjoint conformal calibration, robust neural-network preprocessing, learning curves and per-sample diagnostics.

**Verified public benchmark:** 4,604 materials, 3,705 chemical systems and 23,020 out-of-fold predictions across five models. [GitHub Actions run #13](https://github.com/pauloernestom/materials-property-ml/actions/runs/48797247586) passed all three jobs, including six tests and both notebooks on Python 3.10 and 3.12 and the full CPU benchmark.

| Model | MAE (eV) | RMSE (eV) |
|---|---:|---:|
| Histogram gradient boosting | 0.4837 | 0.8749 |
| Random forest | 0.4884 | 0.8671 |
| Stable PyTorch MLP | 0.5634 | 0.9983 |
| Legacy PyTorch MLP | 1.7880 | 35.5362 |

Mean metrics across five grouped folds. The stable MLP reduced MAE by 68.49% and RMSE by 97.19% relative to the same-run legacy MLP. Per-sample diagnostics identified extreme scaling of a magnetic-moment descriptor for Fe₉Co₇; its absolute prediction error fell from 5,272.43 to 0.0684 eV. Tree models remain the strongest baselines. [Benchmark artifacts](https://github.com/pauloernestom/materials-property-ml/actions/runs/48797247586/artifacts/16529017621) include predictions, feature diagnostics and plots (available until March 11, 2027). CUDA, safeguard ablation and independent external validation remain pending.

### Development roadmap

Two additional projects are planned. The portfolio emphasizes reproducible examples, numerical validation, automated tests and documented scientific limitations.

| Project | Scientific focus | Status |
|---|---|---|
| [Automated XRD Analysis](https://github.com/pauloernestom/automated-xrd-analysis) | Experimental diffraction processing, peak fitting and Williamson–Hall analysis | v0.2.0 implemented |
| [Crystal Structure Engineering](https://github.com/pauloernestom/crystal-structure-engineering) | ASE/pymatgen structures, supercells and defects | v0.1.0 released |
| [Perovskite DFT](https://github.com/pauloernestom/perovskite-dft) | Quantum ESPRESSO electronic structure workflows | v0.1.0 implemented; CI passed |
| [Materials Molecular Dynamics](https://github.com/pauloernestom/materials-molecular-dynamics) | LAMMPS simulations and trajectory analysis | v0.1.0 implemented; CI and actual LAMMPS smoke tests passed |
| [Materials Property ML](https://github.com/pauloernestom/materials-property-ml) | Bandgap prediction and model benchmarking | v0.1.1 implemented; CI and stability benchmark passed |
| [Scientific AI Agent](https://github.com/pauloernestom/scientific-ai-agent) | Tool-assisted scientific reasoning and evaluation | Planned |
| [Materials FEM](https://github.com/pauloernestom/materials-fem) | Finite element thermal transport | Planned |

## Technical Expertise

**Scientific Computing:** Python, numerical methods, scientific data analysis, HDF5, Jupyter, Linux, Git.

**Materials Science:** Semiconductor materials, perovskites, crystallography, photovoltaics, physical chemistry.

**Scientific Characterization:** XRD, GIWAXS, XAS, NEXAFS, spectroscopy, microscopy, and electrochemistry.

**Research Software:** Modular Python packages, NumPy, SciPy, ASE, pymatgen, matminer, scikit-learn, PyTorch, Quantum ESPRESSO and LAMMPS workflow development, automated scientific workflows, interactive visualization, pytest, GitHub Actions, and reproducible computational analysis.

## Current Research and Development Interests

- AI for Science and scientific reasoning
- Computational materials science
- Materials informatics and machine learning
- Scientific software engineering
- Automated experimental and computational workflows
- Atomistic and electronic structure simulations

## Professional Experience

- University of Campinas (UNICAMP), Brazil
- University of California San Diego (UCSD), USA
- Karlstad University, Sweden

## Connect

[LinkedIn](https://www.linkedin.com/in/paulo-ernesto-marchezi/) | [LNES–UNICAMP GitHub Organization](https://github.com/LNES-Unicamp)

Open to international collaborations and opportunities in materials science, scientific computing, computational research, and AI for Science.
