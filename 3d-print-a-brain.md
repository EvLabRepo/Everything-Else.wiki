## High-level script

To run standard preprocessing, use the high-level script **preprocess_PL2017.m** in /mindhive/evlab/u/Shared/ANALYSIS

Command: preprocess_PL2017(subject)   
Example: preprocess_PL2017('408_FED_20160617a_3T2_PL2017')

Output: nii, motion and scripts folders inside subject folder

**preprocess_PL2017.m** creates the [run_summary.txt](#run-summary) file summarizing runs and experiments, identifies functional runs, creates the [data.cfg](#data-config-file) file used for preprocessing, then executes the [evlab_run_preproc.m](#evlab_run_preproc) script with the steps defined in the standard [prepocessing config file](#preprocessing-config-file).

Optional 2nd argument: functional runs, e.g. [5 7 9 11 13 15] (if you need to enter manually)

Optional 3rd argument: [prepocessing config file](#preprocessing-config-file) (to run non-standard types of preprocessing)

## Run summary

The run_summary.txt file lives in each subject folder and shows which scans are functional runs, the number of TRs in each functional run, and which experiment(s) belong to each functional run. If more than one experiment could belong to a functional run (based on the number of TRs), the run summary lists all possible experiments.

If you run standard preprocessing using the [high-level script](#high-level-script), the run_summary.txt will be created automatically. Otherwise create one manually by running this command in terminal:
      
python /mindhive/evlab/u/Shared/Useful_Scripts/summarize_experiments_preproc.py -s <<subject>subject> -o run_summary.txt


An example run_summary.txt file can be downloaded [here](https://www.dropbox.com/s/cl13psg3dzec5er/run_summary.txt?dl=1).

## Data config file

