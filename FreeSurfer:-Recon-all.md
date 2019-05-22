1)     Start up
>FREESURFER_HOME=/software/freesurfer

>source $FREESURFER_HOME/SetUpFreeSurfer.sh

2)     Set your subj dir
>tcsh

>setenv SUBJECTS_DIR /mindhive/evlab/u/*yourpath

> setenv SUBJECTS_DIR /mindhive/evlab/u/Shared/SUBJECTS

3)     Run
>recon-all -s *wanted_subjname* -i $SUBJECTS_DIR/*filename*.nii -autorecon-all

Example

> recon-all -s 629_FED_20170620c_3T2_FreeSurfer -i $SUBJECTS_DIR/629_FED_20170620c_3T2/109000-3.nii -autorecon-all


4)     Wait 20-24 hours :)


Notes on nii file meanings:
w = normalized

c1 = grey matter

c2 = white

c3 = csf


Least suffixes/prefixes are probably the raw nii