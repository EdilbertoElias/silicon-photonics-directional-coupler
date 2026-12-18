# Directional Coupler (Silicon Photonics)

Design of a silicon directional coupler at 1550 nm with Lumerical MODE and FDTD.

Part of my silicon photonics training at the Federal University of Campina Grande (UFCG), in the LIHM lab with VIRTUS-CC, 2024–2025. Simulations use the Ansys Lumerical Python API (`lumapi`), so a Lumerical license is needed to run them. Notebook comments and plot titles are in Portuguese.

## Notebooks

- `Acoplador_Direcional_FDE.ipynb` (MODE, FDE solver): builds the two coupled waveguides, finds the symmetric and antisymmetric supermodes, checks mesh convergence of the effective indices, and computes the coupling length as a function of the gap and the coupled power as a function of the device length.
- `Acoplador_Direcional_FDTD_TE_MODE.ipynb` and `Acoplador_Direcional_FDTD_TM_MODE.ipynb` (FDTD): full device with bends and four ports, field profile, transmission at each port, insertion loss, a sweep of the coupling length, and the response of the chosen length. One notebook per polarization.

`Laboratorio_08.pdf` is the lab report.
