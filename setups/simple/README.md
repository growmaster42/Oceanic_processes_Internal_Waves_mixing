# Internal waves, tides, and mixing setups

This directory contains pyOM3 examples relevant to internal-wave generation and propagation, internal tides, and ocean mixing. The configurations below are the focused examples in this directory; unrelated legacy setups and shared plotting or analysis tools are described separately at the end.

## Focused configurations

| File | Type | Description |
|---|---|---|
| `internal_wave1.ipynb` | Notebook | Non-hydrostatic, two-dimensional x–z slice with uniform stratification. A localized oscillating zonal force radiates internal-wave beams; the forcing frequency determines the beam angle through `cos(theta) = om0/N0`. |
| `tide_eddy1.py` | Script | Internal-tide beam propagating through a balanced eddy. Uses the `nh_simple` configuration with rigid lids. Intended for longer runs, launched with `mpirun -np N python tide_eddy1.py`. |
| `tide_vortical_spec1.py` | Script | Internal-tide beam propagating through a spectrum of balanced eddies. Uses `nh_simple` with rigid lids and is intended for longer runs. |
| `lee_wave1.py` | Script | Internal-wave beam in a background current with a critical layer. Uses periodic boundaries and scaled equations. |
| `column_tke1.ipynb` | Notebook | Single-column, wind-driven mixed-layer deepening using the TKE closure. This is a mixing reference case, not an internal-wave-driven mixing experiment. |

## Running the examples

The notebooks are self-contained examples, with parameters, model setup, initial conditions, time stepping, and plotting in the notebook. The scripts are intended for longer runs and write output such as NetCDF snapshot files.

The examples import pyOM3 from the repository root by default. If running a script from another working directory, set `PYOM3_ROOT` to the directory containing the `pyOM3` package.

Most listed wave and tide cases use `nh_simple`: a non-hydrostatic configuration with periodic horizontal boundaries and rigid lids (where specified). Check the individual file for its grid, forcing, and boundary conditions.

## Remaining setup files

The directory also contains these files that are not part of the focused internal-wave, internal-tide, or mixing examples above:

| File | Type | Contents |
|---|---|---|
| `ml_front1.py` | Setup script | A three-dimensional mixed-layer front with baroclinic instability. It initializes a weakly stratified mixed layer above a stronger pycnocline and a thermally balanced front in `pe_simple`, then runs the unstable configuration and writes `ml_front1.cdf` snapshot output. |
| `plot_snap.ipynb` | Analysis notebook | A reusable plotting utility for an existing `<name>.cdf` snapshot. It detects `pe_realistic` or `nh_simple` variables, and displays surface fields, zonal-mean sections, and mean kinetic energy over time. It does not run a model or generate snapshots itself. |

These are retained as examples or utilities rather than as focused internal-wave configurations. `plot_snap.ipynb` is shared among setups, and `ml_front1.py` is a separate frontal-instability setup rather than a wave or tide case.
