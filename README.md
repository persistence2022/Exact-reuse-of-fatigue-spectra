# When do compressed load spectra preserve fatigue damage in wind turbine towers?

## Reproduce the analysis

Use MATLAB R2024b and Python 3.12 with the packages in `requirements.txt`. The reference comparisons for rainflow counting use Signal Processing Toolbox. The structural, damage and interval calculations use base MATLAB and Python. The drawing workflow has separate dependencies in [artwork/README.md](artwork/README.md).

Change the MATLAB working directory to the folder containing `RUN_REPRODUCIBILITY.m`. Supply the Python executable on PATH or its full path. The following command creates a new directory outside the package.

```matlab
work = tempname;
report = RUN_REPRODUCIBILITY('all', ...
    'PythonExecutable', 'python', 'WorkRoot', work);
disp(report.reproduction_directory)
```

Use a short, unused working path, with room for the nested output directories. The entry point reads the package and writes to the specified work directory. It re-extracts the loading histories, recomputes 36 structural load cases for 12 section variants, evaluates the 144 tower queries, constructs six perturbations of the calibration spectra and calculates interval extrema and calibration ranks. The archive analysis evaluates 25 coefficient intervals for each of 342 records. The comparisons use newly generated numerical tables and the supplied reference values.

The run summary is written to `execution_report.json` in the work directory. Within `report.reproduction_directory`, `results` holds the new estimates and `checks/result_equivalence.csv` reports differences by column. The numerical comparison uses an absolute tolerance of 5 × 10⁻¹⁴ plus 3 × 10⁻¹² times the larger absolute value. The scientific tolerances and the coefficient ranges are specified in [the evaluation design](study/config/evaluation_protocol.txt). The supplementary calculations are in the `supplement` directory of the run.

## Inputs

| Location | Scientific content |
|---|---|
| `raw/histories` | 35 independent ZIP archives containing 342 time histories from the load simulations. Each file retains the channel labels, units and all 55 numeric columns. The first line gives the file name in place of the original machine path. |
| `raw/original_file_manifest.csv` | Run number, volume, member name, byte count, SHA-256 of the distributed record and SHA-256 of the original content after the first line. |
| `raw/load_analysis_manifest.csv` | Design load case, yaw, wind speed, seed where applicable, duration and sample count. The row order defines the run numbers. |
| `study/inputs/core/markov_normalized_long.csv` | Two 128 × 128 mean–range matrices for the 20-year interface spectra, including zero cells. Each row gives the channel, bin indices, source cell, mean, full range, half range and cycle count. The analysis uses full moment ranges in N m. |
| `study/inputs/core/development_queries.csv` | Calibration coefficients. The fitting subset has PrimaryTraining = 1 and GammaM = 1. |
| `study/inputs/core/prior_screen_queries.csv` | Earlier section responses used to choose the principal interval width and to compare controlling locations. |
| `study/inputs/geometry` | Member connectivity, sections, supports, joint data, reference configurations and variant definitions for the two tower topologies. |
| `study/inputs/archive` | Interleaved binary time and moment values, byte offsets, record definitions and loading strata. |
| `study/inputs/efficiency` | Spectra, interval bounds, retained nodes, queries and fatigue parameters used by the indexing comparisons. The entry point rebuilds these inputs. |

The binary file `archive_my_timehistories.f64le` contains IEEE 754 little-endian float64 pairs (time in s, moment about the y axis in N m). The first pair of a record begins at `offset_bytes` in `archive_manifest.csv`. Read `data_rows` consecutive pairs. Columns 1 and 9 of each time history provide the time and the moment at 11.5 m, sampled every 0.05 s. The archive calculations use normalized spectra and equal record or stratum weights as specified for each summary. The tower queries use the two interface matrices and the stresses from separate unit moments of 1 N m at 87.5 m.

## Methods and results

| Location | Content |
|---|---|
| `study/code`, `study/config` | MATLAB functions, independent Python calculations, fatigue parameters and evaluation design. |
| `study/results/geometry` | Displacements, actions, reactions, strain energy, stress transfer and controlling locations. For proportional linear elastic loading, ExternalWork_J is one half of the force–displacement product. |
| `study/results/core` | Pooled spectra, calibration fits, interval representations, queries, damage errors, coverage and interval sensitivity. CoreBytes counts numerical storage for the selected representation. ResidentBytes includes the specified fallback. In each full index, two cumulative moment arrays contain a leading zero. The tabular prefix export lists the positive ranges. |
| `study/results/envelopes` | Endpoints and knee crossings, signed error extrema, calibration bands, constraint ranks, coefficient placements and perturbation curves. |
| `study/results/theory_controls`, `study/checks/science` | Analytical examples, constraint functions and nonnegative reweightings on fixed supports. |
| `study/results/archive/full` | Record-level spectra, domain summaries, query values and aggregates by load case and stratum. |
| `study/results/efficiency` | Numeric storage, agreement across query methods, measured times and paired summaries. |
| `study/figure_data/data` | Structural responses and matched comparisons used by the plotting modules. |
| `tools` | Run preparation, supplementary aggregation and independent checks. |

### Timing measurements

The analysis aggregates two sessions of 21 paired repetitions each. The files `query_timings.csv` and `construction_timings.csv` in `study/results/efficiency` contain the first session. The corresponding files in its `repeat` subdirectory contain the second. Each session comprises 4,998 query timings and 294 construction timings with two MATLAB computational threads. Ratios are formed within repetitions before taking percentiles. To measure local execution times, use a separate copy of the generated analysis directory. The following command writes new measurements to that copy. Execution times depend on the hardware and software environment.

```matlab
trial = tempname;
copyfile(report.reproduction_directory, trial);
addpath(fullfile(trial, 'code', 'efficiency'));
run_efficiency('benchmark', trial);
```

## Drawings

The [panel map](artwork/Panel_sources.csv) gives the data and the plotting function for each panel of Figs. 1–11, Figs. S1–S4 and the graphical abstract. Follow the [drawing instructions](artwork/README.md) to generate editable PowerPoint, MATLAB and Illustrator files and vector exports. The drawing program accepts either the distributed tables or the fresh directory printed by the analysis entry point.
