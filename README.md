# Predicting and Correcting Frequency Bias in Black-Hole Ringdown Fits

This directory contains the revised Letter and Supplemental Material, their six vector figures, the plotting scripts and the processed records used for the comparisons. It is self-contained. The files elsewhere in this repository describe the earlier study of the start time.

## Check the results

Run these commands from the frequency-bias directory with Python 3.10 or later. The checks and the summary use only the standard library. Leave assertions enabled.

```sh
python verify_records.py
python results.py
```

The first command checks the archived inputs and counts. The second reports the controlled sign comparison, the paired frequency errors at both reference SNRs, and the accuracy and time of each prediction method. It uses the stored timing trials without running a new benchmark.

| Quantity | Result | Data |
| --- | --- | --- |
| Agreement of the predicted and fitted signs | 311 of 314 comparable interventions, with 35 bound hits and 35 near zero | [Phase records](phase_records.json) |
| Decrease in mean squared frequency error | 61.9% at SNR 100 and 84.2% at SNR 200 | [Recovery summaries](figure_data.json) |
| Selective nonlinear prediction | 346 nonlinear fits in 8,160 configurations and a paired speedup of 2.53 | [Timing trials](reproduce/timing.json) |
| Discrepancies above 0.1 times the local uncertainty | 315 for projection, 8 for selective fitting and 0 for the optimized nonlinear calculation among 8,126 interior references | [Configuration grid](reproduce/configuration_grid.csv) |

The 521 configurations are selected using a prediction on a source waveform and are shared across corrections. The 40 binaries receive equal weight. The numerical targets have negative displacements in this selection. Controlled changes of sign in Fig. 1 are a separate experiment. The prediction times exclude the target analysis.

## Rebuild the paper

The six vector figures are included. With TeX Live, pdfLaTeX, BibTeX, REVTeX 4.2 and the APS bibliography style installed, run the following command.

```sh
python rebuild.py
```

This creates main.pdf and supplement.pdf. The source files are [main.tex](main.tex) and [supplement.tex](supplement.tex). The bibliography is in [references.bib](references.bib).

## Redraw the figures

Install NumPy and Matplotlib for this optional step. Run the commands below, then rebuild the article to use the new figures.

```sh
python make_figures.py
python make_supp_figures.py
```

The data are documented in [the numerical input guide](reproduce/README.txt), [the main figure notes](figure_sources.txt) and [the supplemental figure notes](supp_figure_sources.txt). The SHA256SUMS.txt manifest covers the released files before local regeneration. Font and PDF metadata can vary by installation.

## Scope

The files reproduce the plots and check summary statistics from processed records. They do not regenerate the raw waveforms, refit the simulated binaries or rerun the timing experiment. The source catalogs and data releases are identified in the paper and the records. No third-party strain or posterior samples are redistributed. The tests with SXS resolution differences do not establish convergence of the RIT evolutions.
