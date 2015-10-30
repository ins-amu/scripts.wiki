Scripts uses / generates a number of files with special meanings

## connectivty folder

### Diffusion image in T1 space

Anything with a `_2_struct` in its name.

### Transforms between DWI & T1 space

- `connectivity/diffusion_2_struct.mat`
- `connectivity/diffusion_2_struct_inverse.mat`

### b=0 image

- `connectivity/lowb.mif`
- `connectivity/lowb.nii.gz`
- `connectivity/lowb_2_struct.nii.gz`

### parcellation / segmentation

- `connectivity/aparc+aseg.nii.gz`
- `connectivity/aparcaseg_2_diff.nii.gz`
- `connectivity/aparc+aseg_reorient.nii.gz`

### T1 white and gray matter structural image

- `connectivity/T1.nii.gz`
- `connectivity/T1_2_diff.nii.gz`

### Magnetic field 

- `connectivity/bvecs`
- `connectivity/bvals`

> bvals contains a scalar value for each applied gradient, corresponding to the respective b-value. bvecs contains a 3x1 vector for each gradient, indicating the gradient direction. The entries in bvals and bvecs are as many as the number of volumes in the dwidata file. You can quickly see the contents of these two files, by typing cat bvals and cat bvecs, respectively. So the ith volume in the data corresponds to a measurement obtained after applying a diffusion-sensitising gradient with a b-value given by the ith entry in bvals and a gradient direction given by the ith vector in bvecs.

[1]

### Diffusion image

- `connectivity/dwi.nii.gz`
- `connectivity/dwi.mif`
- `connectivity/dwi_1.nii.gz`

### Brain mask

- `connectivity/mask.mif`


## References

1. http://fsl.fmrib.ox.ac.uk/fslcourse/lectures/practicals/fdt1/#diffdata