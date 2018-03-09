The MBM (mouse-build-model) pipeline outputs three csv files containing pointers to processed files necessary for statistical analysis.

---

* If `11.1_coil15_distcorr.mnc` is the name of the input volume file, `[VOLUME]` denotes `11.1_coil15_distcorr` *

# transforms.csv contains 10 columns:

* `lsq12_nlin_xfm <- [VOLUME]_N_I_lsq6_lsq12_and_nlin.xfm`

* `overall_xfm <- [VOLUME]__concat_lsq6_N_I_lsq6_lsq12_and_nlin.xfm`
The 3x4 matrix contains the 3x3 lsq6 matrix and 3x1 translation vector.

* `rigid_xfm <- [VOLUME]_lsq6.xfm`
The 3x4 matrix contains the lsq6 transformation (rotation and shear), augmented with the displacement vector.

* `xfm_to_common

* `overall_xfm_to_common

* `native_file <- [VOLUME].mnc`
This is the native input minc file.

* `lsq6_file <- [VOLUME]_N_I_lsq6.mnc`
This is the minc file after having undergone non-uniformity correction, intensity normalization (image processing steps); and lsq6 transformation (rotation, shear, and displacement). 

* `lsq6_mask_file <- [VOLUME]_N_I_lsq6_max_mask.mnc`
This is the mask for `lsq6_file` created by applying the transformation required to register the input atlas to the native file on the input atlas`s mask.

* `nlin_file <- [VOLUME]_N_I_lsq6_lsq12_and_nlin-resampled.mnc`
This is the minc file after having undergone non-uniformity correction, intensity normalization, lsq6, lsq12 and nlin registration.

* `common_space_file