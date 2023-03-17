### Setup

First, we will need to install Higgs Combine tool. Follow the official instructions for (setup with LCG)[https://cms-analysis.github.io/HiggsAnalysis-CombinedLimit/#standalone-compilation-with-lcg]

Then, edit `path_to_repo/limits_tools/prepare_datacard.py` in order to include desired signal points and cuts. Look especially at:
* `lumi` - luminosity for which we want to derive limits,
* `base_path` - should point to histograms directory,
* `signals` - should include all signals you want to include in the limits plot and correct initial number of events generated. Reference cross section doesn't really matter, but if you get errors while trying to run Combine, one thing to try is to change reference cross section for the failing signal (increase or decrease, go by orders of magnitude),
* `n_generated_*` and `cross_section_*` - should correspond to number of generated background events and their cross sections,
* `cuts` - which cuts combination to use for limits calculation,
* `hist_name` - which distribution to use for limits calculation

