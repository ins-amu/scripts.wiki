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

### Diffusion image

- `connectivity/dwi.nii.gz`
- `connectivity/dwi.mif`
- `connectivity/dwi_1.nii.gz`

### Brain mask

- `connectivity/mask.mif`


## References

- http://fsl.fmrib.ox.ac.uk/fslcourse/lectures/practicals/fdt1/#diffdata