This manual will explain how to project SPM-generated data on an average, MNI cortical surface and view it with Freesurfer’s Freeview.

**1. Setup your Freesurfer environment**

Connect to VNC in via bash. In your VNC terminal, type:

export FREESURFER_HOME=/software/Freesurfer/5.3.0
export SUBJECTS_DIR=/software/Freesurfer/5.3.0/subjects
source $FREESURFER_HOME/SetUpFreeSurfer.sh

The last line above re-defines your freesurfer home-directory and subjects-directory. You’ll see your defined paths in its printed output.


**2. Realign an SPM-map with Freesurfer’s average MNI scan**

In your terminal, type: mri_convert <MNI_path> <your_path>
Where <MNI_path> is: /software/Freesurfer/5.3.0/subjects/cvs_avg35_inMNI152/mri/orig.mgz
and <your_path> is the path to your own folder, ending with: /mniImage.nii

Have an anatomical scan that is in the same folder as the map you want to project onto the cortex. Usually, given that we normalize data to SPM’s MNI template, you can use a copy of MNI’s T1 template: /software/SPM8/templates/T1.nii (at this point you should have the mnilmage.nii file and T1.nii file in the same folder).

Use SPM’s coregistration to coregister your anatomical to mniImage.nii (the copy you created of Freesurfer’s MNI brain).

To coregister open SPM by typing spm in MATLAB command line. Click on the button Coregister on the left panel. Click on New Coreg: Estimate & Reslice. Double click on Coreg: Estimate & Reslice, which should have been transferred onto the left panel. Add Reference Image - mnilmage.nii; add Source Image - T1.nii, add Other Images (.img files), i.e. the map/maps you want to project (you cannot coregister the map itself, because these maps do not usually look like a brain – they are only a subset of voxels). Click on Run. You should get separate .nii files for each map that you coregistered using SPM. Coregistered files will have “r” prepended to their name (e.g., “rT1.nii”) 

NOTE: all scans you use in coregistration (including the maps) should be .nii files. If some of them are .img files, it won’t work!
NOTE: if the map you are projecting contains only integers (e.g., each ROI is numbered) you might want to use nearest-neighbor interpolation instead of the default trilinear interpolation.


**3. Create a projection of your map onto a surface**

In your terminal, type:
mri_vol2surf --mov <path_to_map> --o <path_of_output> --hemi lh --regheader cvs_avg35_inMNI152 --projdist 1.5

where <path_to_map> is the full path to the SPM map (.nii file type) you coregistered in step (2); and <path_to_output> is the full path to the output you want (including the file name and .nii suffix).

If you want to project to the right hemisphere instead of the left hemisphere, use rh instead of lh
If you think not all of your data were projected well, you can adjust the projection distance: use either --projfrac (with an argument between 0 and 1), or --projdist (with a distance in mm)

**4. Visualize in freeview**

In your terminal, type: freeview
In the Surfaces tab, load the following surface: /software/Freesurfer/5.3.0/subjects/cvs_avg35_inMNI152/surf/lh.inflated
Change “curvature” from “threshold” to “binary” (for color purposes)
Change the thickness of the yellow crosshairs from 2 to 0 (to make them disappear)
In “overlay”, upload the .nii projection created in step (3)
Underneath the overlay box, there will appear a “configure overlay” button. Click on it to adjust the colors of your map (heat map vs. color-wheel vs. your own definitions) and the range of values that will be colored.
NOTE: if not all values in your map are showing (e.g., there seem to be too few voxels compared to what you remember), it is probably because the range of values to be displayed in “configure overlay” is too narrow, so some of your data are not colored.


Project a set of coordinates (e.g., from previous papers)

To convert an (x,y,z) coordinate from talairach to MNI, use:
theMat = [0.9254 0.0024 -0.0118 -1.0207; -0.0048 0.9316 -0.0871 -1.7667; 0.0152 0.0883 0.8924 4.0926; 0 0 0 1]
[MNI_y, MNI_x, MNI_z, junk] = inv(theMat)*[y; x; z; 1]

Note that your coordinates should be ordered as [column; row; slice] and not [row; column; slice], i.e., [y; x; z]


Upload a copy of: /software/Freesurfer/5.3.0/subjects/cvs_avg35_inMNI152/mri/orig.mgz, using MRIread; call your variable “a”.

To convert from MNI to the voxel space of Freesurfer’s MNI brain, use:
[Col, Row, Slice, junk] = round(inv(a.vox2ras1)*[y; x; z; 1])

Put zeros all across a.vol, and put 1 in your coordinate [Row, Col, Slice]

Save the image under a new name with MRIwrite (e.g., call it “myMap.nii”).

Run steps (3)-(4) above