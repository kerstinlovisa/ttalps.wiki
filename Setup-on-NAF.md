### Access to NAF

In order to run on NAF, first make sure you can login to it - follow instructions [here](https://twiki.cern.ch/twiki/bin/viewauth/CMS/HamburgWikiComputingNAF).


### Conda installation

Side note: this step may not be necessary if one uses "module" commands, but this has not been tested.

* install Miniconda:
```
wget https://repo.anaconda.com/miniconda/Miniconda3-py310_22.11.1-1-Linux-x86_64.sh
bash Miniconda3-py310_22.11.1-1-Linux-x86_64.sh
```
* add these two to `~/.bash_profile`:
```
CONDA_PATH=$HOME/miniconda3
eval "$($CONDA_PATH/bin/conda shell.bash hook)"
```

### Conda environment setup

Setup conda environment with ROOT and necessary packages. 
**Important**: you will need to activate conda environment every time you log in to NAF.

The first command will take a while, so be patient:
```
conda create -c conda-forge --name tta root python=3.8
conda activate tta
conda install scipy
pip install matplotlib
pip install ckmutil
```

### MadGraph installation

Install MadGraph: 
```
wget https://launchpad.net/mg5amcnlo/3.0/3.4.x/+download/MG5_aMC_v3.4.2.tar.gz
tar xvf MG5_aMC_v3.4.2.tar.gz
```
* copy ttalps model from this repo to MadGraph: `cp -R PATH_TO_REPO/UFO PATH_TO_MADGRAPH/models/ttalps/`
* in MadGraph (so running `./bin/mg5_aMC`):
```
install pythia8
install hepmc
install mg5amc_py8_interface
install lhapdf6
```
* modify MadGraph make options:
	* in `PATH_TO_MADGRAPH/Template/LO/SubProcesses/makefile` find line starting with `LINKLIBS` and add at the end (after a space) `-lstdc++`
	* in `PATH_TO_MADGRAPH/Template/LO/Source/make_opts`  find line starting with `FFLAGS += $(GLOBAL_FLAG)` and add at the end (after a space) `-lstdc++`

### Newer CMake

Add this line to your `~/.bash_profile`:

```
alias cmake='/cvmfs/sft.cern.ch/lcg/contrib/CMake/3.13.4/Linux-x86_64/bin/cmake'
```

### HEPMC2ROOT

We will use a modified version of HEPMC2ROOT converter, rewritten in C++ and allowing to store an arbitrary number of daughters per vertex (100 by default). It is included in the repo, but we need to compile it:

```
cd path_to_repo/external_tools/hepmc2root/
g++ hepmc2root.cpp -o hepmc2root `root-config --cflags` `root-config --libs`
```


