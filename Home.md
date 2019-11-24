First you need to start by converting all you DICOM files into MINC files. On the CIC server, there are modules to load that will do this for you. The script I wrote *dcm2mnc.bash* helps achieve that, there are a few things that you need to change in this script:
1. DICOM_directory &rarr; points to directory where all the DICOM files are
2. MINC_directory &rarr; points to existing directory where you want to output the MINC files
3. scan_number &rarr; the correct general scan number (e.g. E3, E8, etc.)
4. exceptions &rarr; which rat scans to exclude because their scan to be used has a different general scan number
5. exceptions.txt &rarr; text file you make separately where you type in the full names of the MNC files that were excluded in exceptions (i.e. their correct scans to be used)

#### dcm2mnc.bash things to change
```bash
DICOM_directory = "/data/near/chris/studies/cfowler_data/DICOM/DICOM_t2/WT*"
MINC_directory = "/data/near/chris/studies/cfowler_data/MINC/MINC_t2/WT*"
scan_number = "E3"
exceptions = "None" #example: "R44|R55"
exceptions.txt
```
