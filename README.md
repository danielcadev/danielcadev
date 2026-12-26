# Daniel Javier Castrillon Pertuz

Software Engineering undergraduate (Politecnico Grancolombiano, 4.65/5.00 GPA) and independent scientific computing researcher.

[Research Portfolio](https://danielcadev.github.io/research/) · [Website](https://danielcadev.github.io) · [Email](mailto:daniel.ca.pe207@gmail.com) · Madrid, Colombia

My work focuses on reproducible scientific data analysis, out-of-distribution generalization in machine learning for physical sciences, and GPU/systems software for scientific workflows. Every study below uses pre-registered protocols, positive controls, null tests, and SHA-256 verified artifacts.

## Selected Scientific Studies

| Project | Domain | Summary | Repository |
| --- | --- | --- | --- |
| **Four-Domain Scientific OOD Audit** | AI for Science | Unified empirical audit of ML generalization and split-conformal uncertainty across superconductors (`SuperCon`), molecular physical chemistry (`MoleculeNet`), single-cell genomics (`PBMC`), and space weather (`GOES`), isolating four distinct domain-shift failure modes. | [Repository](https://github.com/danielcadev/four-domain-scientific-ood-paper) |
| **Lost Light** | Observational Astrophysics | Pre-1957 photographic plate transient audit on Hamburg 0.8 m Schmidt plates in APPLAUSE DR4 (879,572 extracted sources; 90-deg perpendicular re-scan falsification of 36.7% of unmatched candidates; optical coma control calibration; RNAAS submission package). | [Repository](https://github.com/danielcadev/lost-light) |
| **CERN LHC Electroweak & Higgs Audits** | Particle Physics | Independent CMS Open Data audits: Z0 resonance and Collins–Soper forward-backward asymmetry (`A_FB`) with 100,000 charge permutations, plus Higgs four-lepton (`H -> ZZ* -> 4l`) profile-likelihood significance with look-elsewhere correction. | [Electroweak](https://github.com/danielcadev/cern-lhc-electroweak-en) · [Higgs 4l](https://github.com/danielcadev/cern-higgs-4lepton-audit) |
| **SuperCon Tc Phase 2** | Materials Science | Leave-chemical-family-out generalization and conformal uncertainty audit on 21,263 superconductor records (demonstrating 5.09 K random MAE vs 24.27 K family-holdout MAE and 90% conformal collapse to 51.1% overall / 11.0% on Cu–O). | [Repository](https://github.com/danielcadev/supercon-tc-deep) |
| **LIGO Sub-Threshold GW Audit** | Gravitational Physics | Reproducible H1/L1 matched-filter, unphysical time-slide false-alarm rate, and 600-injection efficiency audit on GWOSC strain data (5/5 catalogued GWTC mergers recovered; 0 false sub-threshold claims). | [Repository](https://github.com/danielcadev/gw-ligo-subthreshold-audit) |
| **IntCal20 Archaeological Radiocarbon Audit** | Computational Archaeology | From-scratch Bayesian IntCal20 radiocarbon calibration on 2,608 AIDA determinations quantifying Hallstatt plateau interval inflation (1.74x width, 54.25% multimodal posteriors). | [Repository](https://github.com/danielcadev/archaeology-radiocarbon-audit) |

## Open-Source & Engineering Contributions

- **Vesuvius Challenge / ScrollFiesta:** Merged 3D mesh reconstruction fix ([PR #29](https://github.com/Hob3rMallow/scrollfiesta_public/pull/29)) removing a coincident-triangle defect while preserving 5,139 original oriented faces.
- **GPU Shader Engineering:** Merged SPIR-V shader refactor reducing duplicated byte-write call sites from 147 to 3, validated across AMD and NVIDIA hardware.
- **Production Engineering:** Built production data pipelines, multimodal extraction workflows, and B2B platforms at Mitiquete SAS and TripEuropa.

## Technical Stack

- **Scientific Computing:** Python, NumPy, SciPy, Astropy, scikit-learn, PyTorch/ROCm, ADQL/TAP, FITS/ROOT/HDF5
- **Systems & Languages:** Rust, C/C++, TypeScript, Linux, Docker, Git, Vulkan/SPIR-V
