# How to Run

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

## Data Exploration and Modeling

Prerequisite software packages

- [Python 3.7](https://www.python.org/)
- [NiBabel](https://nipy.org/nibabel)
- [Nilearn](https://nilearn.github.io)
- [BrainIAK](https://brainiak.org)

I developed the data exploration and modeling in Python using Anaconda and Juypter Notebook. Once you have the prerequisite software installed, follow these steps.

1. Open up a terminal and run `anaconda-navigator`.
2. Choose the virtual environment that has the prerequisite packages.
3. Launch the 'Jupyter Notebook' application in Anaconda.
4. Navigate to the where the `*.ipynb` scripts are located and open the script that you want.
5. Run the script in Jupyter notebook to explore and analyze the data.