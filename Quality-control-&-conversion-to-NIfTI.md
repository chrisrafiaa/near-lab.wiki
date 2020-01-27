Quality control section - add in later with examples

######Converting to NIfTI

Once you have all the processed MINC files, they will need to be converted into NIfTI format to be able to use the [two_level_dbm pipeline](https://github.com/CoBrALab/twolevel_ants_dbm).

The conversion is done using the [mnc2nii](http://bic-mni.github.io/man-pages/man/mnc2nii.html) command. An example script would be [mnc2nftii.bash](https://github.com/chrisrafiaa/near-lab/blob/master/scripts/mnc2nftii.bash).

Its possible to get the following warning message: ***“WARNING: range of input exceeds range of output format”***. a common reason for this warning message is that the preprocessed files are not in the same orientation as the template file (in our case Fischer344_template.nii from [here](https://zenodo.org/record/3555556#.Xi794BNKjRY)), this would need to be fixed in the preprocessing stage.

