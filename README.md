# Computational Systems Biology, practical material

Hands-on sessions for **Biología de Sistemas Computacional** (42589), Master's in
Bioinformatics, ETSE, Universitat de Valencia. Arnau Montagud, I2SysBio (CSIC-UV).

Click the badge of the session. Everything runs in your browser, there is nothing
to install.

| Session | Topic | Launch |
|---|---|---|
| **S8** | **Signalling**: Boolean modelling of signalling networks (GINsim, bioLQM, MaBoSS) | [![Binder](https://mybinder.org/badge_logo.svg)](https://mybinder.org/v2/gh/ArnauMontagud/CSB_signalling/HEAD?urlpath=lab/tree/practical_signalling.ipynb) |
| **S9** | **Personalisation**: cell-line specific models from omics data (PROFILE) | [![Binder](https://mybinder.org/badge_logo.svg)](https://mybinder.org/v2/gh/ArnauMontagud/CSB_personalisation/HEAD?urlpath=lab/tree/practical_personalisation.ipynb) |
| **S10** | **Metabolism**: constraint-based modelling and flux balance analysis (COBRApy) | [![Binder](https://mybinder.org/badge_logo.svg)](https://mybinder.org/v2/gh/ArnauMontagud/CSB_metabolic/HEAD?urlpath=lab/tree/practical_metabolic.ipynb) |

## Two rules for every session

1. **Binder keeps nothing.** Download your notebook with `File > Download` when
   you start and again before you leave. The copy you download is what you hand in.
2. **Ten minutes without activity closes your session.** Download before the break.

## Working on your own machine

Each repository has an `INSTALL.md` with a tested conda environment. It is not
needed for the class.

## Previous editions

Every edition is kept as a git tag in each repository (for example `2025-26`),
with the notebooks, models and data exactly as they were delivered that year.

From 2026-27 on, each repository also pins its software environment, so an
edition can be relaunched on Binder as it ran in class: put its tag in place of
`HEAD` in the badge link.

```
https://mybinder.org/v2/gh/ArnauMontagud/<repository>/<tag>
```

The `2025-26` tags come from before the pinning. They keep the material, but
Binder would install today's versions of the software, so they are a record of
what was taught rather than something guaranteed to run. The signalling one,
for instance, would stop at the attractor analysis: with the GINsim build and
the Java version that conda installs today, `biolqm.fixpoints` is missing.

## Repositories

- **S8, signalling**: [CSB_signalling](https://github.com/ArnauMontagud/CSB_signalling)
- **S9, personalisation**: [CSB_personalisation](https://github.com/ArnauMontagud/CSB_personalisation)
- **S10, metabolism**: [CSB_metabolic](https://github.com/ArnauMontagud/CSB_metabolic)
