# Methods

This document describes the method in enough detail to reproduce the study. It is updated as each step is completed. Items marked **TBD** are not yet decided.

## 1. Study site

- Bougainville Reef, northern Coral Sea (centre approximately 15.50°S, 147.10°E).
- Depth classes for connectivity: shallow reef (<30 m) and deep/mesophotic (>30 m).

## 2. Modelling approach

- Hydrodynamics: Delft3D-FM (flexible mesh), two-way coupled with SWAN for waves.
- Particle tracking: OceanParcels, run offline on the Delft3D-FM output.
- Grid resolution: 50 m on the reef, coarsening offshore.
- Temporal window: November to January of one selected year, chosen for low thermal stress and few tropical cyclones (**TBD**: year, from NOAA Coral Reef Watch and IBTrACS).

## 3. Forcing

- Parent / boundary data: eReefs GBR4 2.0 (4 km), per the [CSIRO GBR4 documentation](https://research.csiro.au/ereefs/models/model-outputs/gbr4/). Local copy on NCI: `/g/data/fx3/gbr4_2.0/`. Domain bounds from the coordinate arrays of `gbr4_simple_2010-09.nc`: latitude -28.696 to -7.012, longitude 142.169 to 156.886. The reef centre (-15.50, 147.10) lies inside these bounds.
- Tides: **TBD** (e.g. TPXO).
- Winds and waves: **TBD**.

## 4. Particle release and tracking

- Release depths: shallow (<30 m) and deep (>30 m) reef patches (**TBD**: patch definition and number of particles).
- Release timing: spawning nights within the window (**TBD**: lunar and spawning timing).
- Tracking duration: **TBD** (based on competency period from the literature).
- Mortality and competency: **TBD**.
- Horizontal diffusion: **TBD**.

## 5. Connectivity metric

- **TBD**: definition of source and sink cells, transition matrix and the depth-class restrictions.

## 6. Validation

- **TBD**: available water level, current and wave observations at or near Bougainville.
