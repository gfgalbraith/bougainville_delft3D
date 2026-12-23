# Bougainville Reef nested hydrodynamic model

## Science question

How does shallow-depth (<30 m) and mesophotic (>30 m) coral reef connectivity at Bougainville Reef (Coral Sea) depend on the reef-scale circulation? The study will couple a 50 m nested Delft3D-FM hydrodynamic model with Lagrangian particle tracking during the November–January coral spawning window.

## Status

Planning and setup. See [docs/LOG.md](docs/LOG.md) for the latest work and [docs/DECISIONS.md](docs/DECISIONS.md) for why we made each choice.

## Repository layout

- `docs/METHODS.md`: the reproducible method (forcing, grids, parameters, validation)
- `docs/DECISIONS.md`: design decisions and their reasoning
- `docs/LOG.md`: dated working log of runs, changes and next steps
- `config/`: model and run settings
- `scripts/`: preprocessing, PBS job submission, particle tracking, analysis
- `notebooks/`: exploratory analysis and figures
- `paper/`: manuscript and figure-generation code (later)

Large inputs and outputs are not stored in git. They live under `/g/data/xe19/gg1809/` on NCI Gadi and are excluded by `.gitignore`.

## Working on the project

Both the local copy (Mac) and the Gadi copy are clones of the same GitHub repository. Edit and commit on one side, then `git pull` on the other. Avoid editing the same file on both sides.

## Reproducing the study

Full steps will be filled in in [docs/METHODS.md](docs/METHODS.md) as they are established. Each run must record the git commit, software versions, input dataset identifiers, random seed and PBS job ID in [docs/LOG.md](docs/LOG.md).
