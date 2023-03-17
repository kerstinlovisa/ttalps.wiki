### Setup

First, we will need to install Higgs Combine tool. I would recommend to put it outside of the repo directory - perhaps in some common space, since this tool can be used for other analyses in as well and is not strictly related only to ttalps. Follow the official instructions for (setup with LCG)[https://cms-analysis.github.io/HiggsAnalysis-CombinedLimit/#standalone-compilation-with-lcg]

Then, edit `path_to_repo/limits_tools/prepare_datacard.py` in order to include desired signal points and cuts. Look especially at:
* `lumi` - luminosity for which we want to derive limits,
* `base_path` - should point to histograms directory,
* `signals` - should include all signals you want to include in the limits plot and correct initial number of events generated. Reference cross section doesn't really matter, but if you get errors while trying to run Combine, one thing to try is to change reference cross section for the failing signal (increase or decrease, go by orders of magnitude),
* `n_generated_*` and `cross_section_*` - should correspond to number of generated background events and their cross sections,
* `cuts` - which cuts combination to use for limits calculation,
* `hist_name` - which distribution to use for limits calculation

### Running

To be sure there are no conflicts with other settings, for instance from the setup script in the repo, I'd suggest to open a new terminal session. Then, go to `HiggsAnalysis/CombinedLimit/` and source the environment with `source env_lcg.sh`. 

From the same directory, run the script prepared in the previous point: `path_to_repo/limits_tools/prepare_datacard.py`. This should produce `limits_*.root` file with limit graphs inside.

### Plotting

There are two scripts for limits plotting:
* `plot_limits.py` - plots brazil plots (with uncertainties) both as a function of alp mass and lifetime,
* `compare_limits.py` - allows to plot limits from different files (e.g. with different cuts) with different colors. Doesn't include uncertainties and doesn't show limits as a function of lifetime.

Both scripts should be quite self-explanatory - open them and change path(s) to input files + style of lines if needed. They will both produce pdf files with the results in the directory from which they are ran.