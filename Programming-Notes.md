I'm using this file as a scratch pad for random notes that I've been given regarding the project. You can disregard this file.

## Writing Notes

Generally, the first paragraph should be about what is currently known in the field, the 2nd paragraph (or the end of the first) should be about what is missing. 3rd paragraph is what you propose to do, 4th how you will do it and your last paragraph is a summary and what your proposal will add to the literature (by looping back to what you talked about in the intro). In your case, you spent too much time and gave too many details about ISC. It gave the impression that the proposal is about ISC. When in fact, ISC is one type of neural data you will use in your ML stuff. So I changed the intro (using something I have written in the past) to more generally describe the state of understanding cognition in kids.

## Programming Notes

### Matlab

To start up Matlab 2014, navigate to `/software/matlab/R2014a/bin` and then open a terminal in this folder. Then run `./matlab` to start up Matlab 2014.

---

Steps to set Matlab 2014 as the default matlab command (instead of Matlab 2020):

1. To check availability, type command: module avai
2. To unload a default module (eg. matlab/2020a), type command: module unload matlab/2020a
3. To load a non-default module (eg. matlab/2014a), type command: module load matlab/2014a

---

If you get this error:

```matlab
Caught "std::exception" Exception message is:
FatalException(unknown)
MATLAB:dispatcher:loadLibrary Can't load '/software/matlab/R2014a/bin/glnxa64/libmwmm_rmidd_mi.so': /lib/x86_64-linux-gnu/libfontconfig.so.1: undefined symbol: FT_Done_MM_Var.
```

Load Matlab using the following command:

```bash
LD_PRELOAD='/software/matlab/R2014a/bin/glnxa64/libmwmm_rmidd_mi.so' ./matlab
```

The error comes from Matlab not having enough memory to load the library. So, this will preload the library to prevent the error.

### [Jupyter Notebook](https://www.dataquest.io/blog/jupyter-notebook-tips-tricks-shortcuts/)

```
# this will execute and show the output from
# all code cells of the specified notebook
%run ./two-histograms.ipynb
```

```
# Before Running
%load ./hello_world.py
```

```
data = 'this is the string I want to pass to different notebook'
%store data
del data # This has deleted the variable
%store -r data
print(data)
```

```
%pdb
```

- Convert notebooks to html files using the File > Download as > HTML Menu option.
- 

## Data Notes

Input: Functional Connectivity (FC)
Labels: Cognitive measures (NIH, WISC)

- Beware of duplicate folders/subjects
- Maybe ignore ages 5/6 due to noise
- Each nifti file in saveresids is a data point every 800 msec.
- Don't merge the release folders as that will mess up AA (since it tracks paths to remember what stage of preprocessing it's at). Instead, only copy the end results out.

Raw Data Paths/Locations (Number Unprocessed Subjects)

- `/imaging/owenlab/klyons/fMRI/CBS_DevCog/BioBankData` (186)
- `/imaging2/owenlab/wilson/MovieData` (311)
- `/imaging3/owenlab/wilson/MovieData` (546)

Raw Data Filenames

- Structural: sub-5089595_acq-HCP_run-02_T1w_defaced_blocked.nii
- Functional: sub-NDARDD073JKZ_task-movieDM_bold.nii

Label Paths/Locations

- `/imaging3/owenlab/bpho/Biobank Labels/data-2020-07-21T15_31_07.904Z.csv` (Outdated)
- `/imaging3/owenlab/bpho/Biobank Labels/BehavData.csv` (Kathleen dataset)
- `/imaging3/owenlab/bpho/Biobank Labels/Scores_Cog&SES&Dx_Feb2 2021.csv` (Newest)

Final Preprocessing Output Folder Example: `Age7/BioBank_Analysis/aamod_firstlevel_modelestimate_saveresids_00001/sub-NDARDT181RP4`

ISC Example: `/imaging/owenlab/klyons/fMRI/CBS_DevCog/BioBankData/Age7Data/BioBank_Analysis/aamod_moviecorr_summary_00001/NDARCM135DVC`

## Age Group Sankey Diagram

```
All ages (6-16) [678]
All ages (6-16) [185] Bin 1 (6-9)
All ages (6-16) [231] Bin 2 (9-12)
All ages (6-16) [178] Bin 3 (12-16)

:All ages (6-16) #000000
:Bin 1 (6-9) #DDDDDD
:Bin 2 (9-12) #808080
:Bin 3 (12-16) #333333
```

## Useful Links

- https://stackoverflow.com/questions/23075397/python-how-to-edit-an-installed-package
- https://stackoverflow.com/questions/39870642/matplotlib-how-to-plot-a-high-resolution-graph
- [Automatic Analysis Wiki](https://github.com/automaticanalysis/automaticanalysis/wiki)
- [GitHub Wiki Docs](https://docs.github.com/en/github/building-a-strong-community/about-wikis)
- [A Recipe for Training Neural Networks](https://karpathy.github.io/2019/04/25/recipe/)
- https://scikit-learn.org/stable/common_pitfalls.html
- https://matplotlib.org/stable/gallery/color/named_colors.html
- https://matplotlib.org/stable/tutorials/colors/colormaps.html
- https://seaborn.pydata.org/tutorial/color_palettes.html?highlight=palette
- https://nilearn.github.io/modules/reference.html
- https://scikit-learn.org/stable/user_guide.html