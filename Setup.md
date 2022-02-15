# How to Run

The following instructions detail how to set up the data processing that I used. There are two main and different stages that the data went through: preprocessing and modeling. Preprocessing was done in Matlab using the Automatic Analysis (AA) package. After the data was preprocessed, it was used to train machine learning models in Python.

## Preprocessing

Prerequisite software packages

- Matlab 2014a
- SPM 8
- [AA 4](https://github.com/automaticanalysis/automaticanalysis/)
- [MarsBaR 0.44](http://marsbar.sourceforge.net/)
- FSL 6.0.1

I used this exact list of software packages to preprocess the data, but you can modify my code for your software setup. Once you have the prerequisite software installed, follow these steps.

1. Modify the paths in `aa_user_bpho.m` to match where your data is located and where you want to put the processed data.
2. Confirm that the preprocessing modules in `aap_tasklist_bpho.xml` are the ones that you want to run. You may want to change some modules for your use case.
3. Run the script `aa_user_bpho.m` in Matlab to preprocess the data. The console should output a lot of text showing it's progress.

## Modeling

Prerequisite software packages

- [Python 3](https://www.python.org/)
- [Anaconda](https://www.anaconda.com/)

### Initial Setup

1. Download/clone the repo to some location on your computer. If you're using the command line, run `git clone https://github.com/Brian-Pho/MSc_Research-Project` to clone the repo.
2. Run `conda env create -f [repo_location]/environment.yml` to recreate the Anaconda environment. This may take some time as Anaconda downloads all of the necessary packages.
3. Run `source activate venv` to activate the environment. You'll know this worked if the command line has `(venv)` to the left of your username now.
4. Run `python -m ipykernel install --user --name venv --display-name "venv"` to link Jupyter Notebook with the Anaconda environment (see [this](https://ipython.readthedocs.io/en/stable/install/kernel_install.html#kernels-for-different-environments) for more details).
5. Run `python [repo_location]/src/setup.py develop` to install the custom Python package for this repo (see [this](https://www.pythonlikeyoumeanit.com/Module5_OddsAndEnds/Modules_and_Packages.html) for more details). I've been having problems with this so if this doesn't work or you don't want to do this, you can try restarting Anaconda. Another solution is to run the following Python snippet in a Jupyter notebook or the command line (make sure you're in the 'venv' environment):

```
import sys
custom_pkg_src = '[repo_location]/src/'
if not custom_pkg_src in sys.path:
    sys.path.insert(0, custom_pkg_src)
```

I developed the data exploration and modeling in Python using Anaconda and Jupyter Notebook. Once you have the prerequisite software installed, follow these steps.

### Running the analysis and modeling

1. Open up a terminal and run `anaconda-navigator`.
2. Choose the virtual environment that has the prerequisite packages, this should be 'venv' if you followed the initial setup.
3. Launch the 'Jupyter Lab' or 'Jupyter Notebook' application in Anaconda (they're functionally the same, but I prefer Lab's UI).
4. Navigate to the where the `*.ipynb` scripts are located and open the script that you want (the 'src' folder in the cloned repo).
5. Change the kernel from the default one to the Anaconda 'venv' one. Go to 'Kernel' -> 'Change kernel' -> 'venv'.
6. Run the script in Jupyter notebook to explore, analyze, and model the data.

NOTE: A lot of the code is somewhat "hacky" in that if I needed to quickly change a dataset population or filename, I've commented out the original option. So, if the script doesn't run perfectly, know that some of the code was changed between runs and may require fixes.