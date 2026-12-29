# The Information Cost of Free Overtone Amplitudes in Black-Hole Ringdown Fits

**Hao-Kang Chen, Pan-Pan Wang and Cheng-Gang Shao**

Processed data, numerical checks and figure scripts · v43  
[Project repository](https://github.com/CHKhust/kerr-qnm-validity-boundary) · [Start-time boundaries for 40 SXS binaries](start_checks.csv)

The analysis asks when an extra free overtone amplitude makes it harder to measure a shift of the fundamental frequency. The data distinguish two experiments. In one, each model selects its own start using one noise batch and is evaluated on the other. In the second, both models use a common start and the fits are extended in time. The fractional loss of Fisher information, the excess variance and the change in mean squared error are different observables.

## Reproduce the comparisons

Extract the archive or clone the repository. From the directory containing this README, run the commands below. The reference environment uses Python 3.11.9. Use a fresh environment to install the pinned packages. The checks and plots run offline once those packages are installed.

```sh
python -m pip install -r requirements.txt
python -B verify.py --quick
python -B verify.py
python -B plots/run_all.py
```

The quick and full checks validate the SHA-256 manifest, reconstruct the scalar starts and test the information fractions and start-time comparisons. The full run also checks model selection, noise-batch comparisons, fixed-start extensions, uncertainty estimates and the residual-curvature calculation. It ends with `All release checks passed.` Keep Python assertions enabled. For a minimal selection of comparisons using only the standard library, run `python -B v34/check_comparisons.py`.

The plot scripts write eight PDF components for three main and four supplemental figures into `plots/output/`. See the [plotting notes](plots/README.md) for the figure map and font fallback.

## Find the data

| Location | Contents |
| --- | --- |
| [start_checks.csv](start_checks.csv) | The 40 SXS binary identifiers, measured start-time boundaries on two grids and two start predictions. |
| [v34/](v34/README.md) | Processed inputs and statistics, including the 52-binary primary sample, selection and duration tests, additional controls and verification scripts. The folder retains the numerical archive identifier. |
| [S7_replay/](S7_replay/README.md) | Reconstruction of the historical scalar start predictions using the distinct calibration and source-regression inputs. |
| [checks/geometry_replay/](checks/geometry_replay/README.md) | Frequency information on the continuous half-line and on finite sampled grids, averaged over the 40 RIT binaries. |
| [checks/diagnostics.py](checks/diagnostics.py) | Calibration, grouped validation, whitening and the three historical start predictors. |
| [plots/](plots/README.md) | Plotting code, processed figure tables and phase inputs. |

The primary comparison counts 40 RIT and 12 SXS binaries, using the finer SXS resolution for each count. The 40 SXS binaries in the historical start test form a separate sample. Time is measured relative to the amplitude peak in units of the initial mass, with G = c = 1. In `start_checks.csv`, `fine` and `coarse` are measured boundaries. The columns `projected` and `scalar` give predictions. The copies under `v34/` and `S7_replay/` are byte-identical to the root file.

[baselines.csv](checks/baselines.csv) adds the direct radial basis function (RBF) prediction. Relative to the fine-grid boundaries, the mean absolute timing errors for the projected, scalar and direct predictors are 1.0, 3.9 and 2.0 initial-mass units. The [RBF grid](checks/rbf_grid.csv) contains the 16 archived grouped validation scores. The diagnostic script rescores the stored predictions and identifies the minimum tabulated score. It does not retrain the direct RBF model. The scalar reconstruction in S7 uses a rounding convention that recovers the stored predictions. The original rounding code was unavailable.

## Scope and provenance

The inputs are processed numerical-relativity results from the RIT and SXS catalogs and derived simulation summaries. The release verifies reported comparisons from these records. It does not include the raw waveforms, the complete set of noisy time series, or the original fitting infrastructure. The GW250114 calculation is an estimate using published parameters and noise spectra. No new parameter estimation on the observed strain is implied.

The numerical tables and arrays retain their original values. The two numerical supplements are distributed in expanded form, with documentation and checksums for this release. The standalone plot code replaces the need to distribute figure PDFs. The checks do not require the earlier repository ZIP. Cite the archived version used in your analysis and credit the original waveform catalogs as appropriate.
