# Working log

Dated entries, newest at the bottom. For each model run, record: git commit hash, Delft3D-FM and OceanParcels versions, input dataset names and identifiers, random seed, PBS job ID, and outcome.

## 2026-12-23

- Read three reference papers: Ani et al. (2024), Takeyasu et al. (2023), Bensadon et al. (2026).
- Agreed design: Delft3D-FM with SWAN, OceanParcels, Nov–Jan window, Gadi project xe19.
- Set up the GitHub repository and connected both the Mac and Gadi via SSH keys.
- Created the repository structure and starter docs.

- Corrected the study site to the northern Coral Sea (centre approximately 15.50°S, 147.10°E). An earlier draft placed it near 155°E in error.
- eReefs GBR4 documented as the parent model. Domain bounds not yet verified against the data.

**Next steps**

- Verify the GBR4 domain bounds from the dataset's lat/lon coordinates, and confirm the reef sits inside them.
- Select the November–January year using NOAA Coral Reef Watch and IBTrACS.
- Check the Delft3D-FM and OceanParcels installs available on Gadi.
