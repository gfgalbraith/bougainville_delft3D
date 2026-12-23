# Decisions

Each entry records a choice, the reason for it, and the alternatives considered. Add new entries at the bottom with the date.

## 2026-12-23: Hydrodynamic solver is Delft3D-FM

- **Choice:** Delft3D-FM (flexible mesh) rather than Delft3D 4 (structured nests).
- **Reason:** a flexible mesh refines smoothly from 50 m on the reef to coarser cells offshore, avoiding multiple nested interfaces. Bensadon et al. (2026) used the same approach on a comparable reef.
- **Alternative:** Delft3D 4 with structured nesting, which is simpler to set up but needs more nested interfaces.

## 2026-12-23: Waves coupled via SWAN

- **Choice:** SWAN coupled to Delft3D-FM.
- **Reason:** wave forcing matters on the shallow reef flats (<30 m).

## 2026-12-23: Particle tracking with OceanParcels

- **Choice:** OceanParcels.
- **Reason:** used by Ani et al. (2024) and Bensadon et al. (2026) for reef connectivity, so results are comparable with the literature.

## 2026-12-23: Simulation window is November to January of one year

- **Choice:** a three-month window across the coral spawning season, not a multi-decade run.
- **Reason:** keeps compute within the xe19 allocation. The year will be chosen for low thermal stress and few cyclones.
- **Pending:** the specific year (**TBD**).

## 2026-12-23: Compute on NCI Gadi under project xe19

- **Choice:** Gadi under project xe19, with user gg1809.
- **Reason:** the allocation available to the project.
