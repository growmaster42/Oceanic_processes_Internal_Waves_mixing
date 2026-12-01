# Internal waves, tides, and mixing setups

This directory contains pyOM3 examples relevant to internal-wave generation and propagation, internal tides, and ocean mixing. The configurations below are the focused examples in this directory; unrelated legacy setups may still be present until removed separately.

## Focused configurations

| File | Type | Description |
|---|---|---|
| `internal_wave1.ipynb` | Notebook | Non-hydrostatic, two-dimensional x–z slice with uniform stratification. A localized oscillating zonal force radiates internal-wave beams; the forcing frequency is below the buoyancy frequency, setting the beam angle. |
| `tide_eddy1.py` | Script | Internal-tide beam propagating through a balanced eddy. Uses the `nh_simple` configuration with rigid lids. Intended for longer runs, launched with `mpirun -np N python tide_eddy1.py`. |
| `tide_vortical_spec1.py` | Script | Internal-tide beam propagating through a spectrum of balanced eddies. Uses `nh_simple` with rigid lids and is intended for longer runs. |
| `lee_wave1.py` | Script | Internal-wave beam in a background current with a critical layer. Uses periodic boundaries and scaled equations. |
| `jets_waves_nh1.py` | Script | Two unstable jets balanced to second order, with a random wave field initialized from the scaled GM spectrum. The setup decomposes the evolving state into balanced and wave components using `nh_simple`. |
| `column_tke1.ipynb` | Notebook | Single-column, wind-driven mixed-layer deepening using the TKE closure. This is a mixing reference case, not an internal-wave-driven mixing experiment. |

## Running the examples

The notebooks are self-contained examples, with parameters, model setup, initial conditions, time stepping, and plotting in the notebook. The scripts are intended for longer runs and write output to netCDF files as described by each setup.

The examples import pyOM3 from the repository root by default. If running a script from another working directory, set `PYOM3_ROOT` to the directory containing the `pyOM3` package.

Most listed wave and tide cases use `nh_simple`: a non-hydrostatic configuration with periodic horizontal boundaries and rigid lids (where specified). Check the individual file for its grid, forcing, run length, and output details.

## Scope note

This README identifies the configurations relevant to internal waves, tides, or mixing, but the directory has not yet been reduced to only these files. Other setups and shared plotting or analysis files may remain; review and remove those separately if a strictly curated directory is required.
