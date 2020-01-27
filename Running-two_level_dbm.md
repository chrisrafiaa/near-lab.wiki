IMPORTANT NOTE: twolevel_dbm should be run inside a [tmux](https://askubuntu.com/questions/8653/how-to-keep-processes-running-after-ending-ssh-session) session to avoid interruptions.
[twolevel_ants_dbm](https://github.com/CoBrALab/twolevel_ants_dbm) is a python pipeline written by the cobra lab for statistical analysis of deformation based morphometry outputs.

To run this pipeline, a CSV file needs to be made with absolute paths of the NIFTI files. 

After running CSV_abs_path.py, you will get a sorted list with full paths to the NIFTI files in the specified directories. You need to go into those files and ensure all the ID's are correct and consistent before running the next script that will give the final CSV used as input for twolevel_dbm.