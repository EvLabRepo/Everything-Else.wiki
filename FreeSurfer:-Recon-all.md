1)     Start up
>FREESURFER_HOME=/software/freesurfer

>source $FREESURFER_HOME/SetUpFreeSurfer.sh

2)     Set your subj dir
>tcsh

>setenv SUBJECTS_DIR /mindhive/evlab/u/*yourpath

> setenv SUBJECTS_DIR /mindhive/evlab/u/Shared/SUBJECTS

3)     Run
>recon-all -s *wanted_subjname* -i $SUBJECTS_DIR/*filename*.nii -autorecon-all

4)     Wait 20-24 hours :)