Quality control section - add in later with examples

######Converting to NIfTI

Once you have all the processed MINC files, they will need to be converted into NIfTI format to be able to use the [two_level_dbm pipeline](https://github.com/CoBrALab/twolevel_ants_dbm).
The conversion is done using the [mnc2nii](http://bic-mni.github.io/man-pages/man/mnc2nii.html) command. An example script would be [mnc2nftii.bash](https://github.com/chrisrafiaa/near-lab/blob/master/scripts/mnc2nftii.bash)