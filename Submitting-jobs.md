### Check that MadGraph works fine

You can check that MadGraph works with:
```
cd PATH_TO_MADGRAPH
./bin/mg5_aMC`
import model --modelname ttalps
generate p p > t t~ ax
```

### Setting up paths

All MadGraph production tools are located in `PATH_TO_REPO/madgraph_production_tools`. There are some paths that you will have to update in the scripts:

* open `run_production.sh` and set:
    * `user_base_path` - path to there `madgraph_production_tools` directory is located,
    * `output_path` - path to a DUST directory where output files should be stored,
    * `python_path` - path to the python3 executable within your Conda environment,
    * `PYTHIA8DATA` - location of the MadGraph installation of Pythia8 (change the beginning of the path to your MadGraph installation, the rest should be fine).

* open `run_production.py` and set:
    * `python_path` - path to the python3 executable within your Conda environment,
    * `mg_path` - path to the MadGraph executable,
    * `hepmc_path` - path to `hepmc2root.py` script within this repo (it's important to use the version from `external_tools/hepmc2root`, since it was modified to include up to 3 daughters),
    * `pythia_path` - location of the MadGraph installation of Pythia8 (change the beginning of the path to your MadGraph installation, the rest should be fine).


### Submitting jobs

Now you're ready to submit production jobs to HTCondor. Open `run_production.sub`:
* `arguments` line specifies which process you want to generate, how many events per job and ALP mass (if applicable),
* `queue` line at the bottom specifies how many jobs will be submitted.

Before submitting, create directories for logs: `mkdir -p error output log`.


Now you can run `condor_submit run_production.sub` to submit your jobs.
To monitor jobs, run `condor_q`. Once finished, ROOT files will appear in the specified DUST directory.





