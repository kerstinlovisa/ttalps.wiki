Setup of virtual environment

For running the code with all necessary libraries, run with python3 venv as: 
```
python3 -m venv env.
source env/bin/activate
pip install -r requirements.txt
```

### Running Jupyter Notebooks on lxplus

In lxplus start jupyter notebook with no browser: 
```
jupyter notebook --no-browser --port=<port-number>
```
Specified port number is optional.
On local computer tunnel the remote local host with 
```
ssh -N -f -L localhost:8888:localhost:<port-number> <username>@lxplus<7xx>.cern.ch
```
for current lxplusnumber 7xx, and enter password
In browser type ```localhost:8888 ```
For VS code only first step is needed, then open browser under PORTS is VS code.


### Running Jupyter Notebooks on NAF
More information on using Jupyter Notebook on NAF can be found [here](https://confluence.desy.de/display/IS/Jupyter+on+NAF).

DESY JupyterHub can be used in browser connected to NAF with a NAF account [here](https://naf-jhub.desy.de/).
To use Python virtual environment:
```
source env/bin/activate
ipython kernel install --user --name=${DISPLAY-NAME} 
```
The you can choose your virtual environment kernel for your notebook.

