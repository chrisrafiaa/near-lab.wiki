Welcome to the near-lab wiki!
```bash
# removing the file names that arent using the same scan number
egrep -v ${exceptions} fileNames.txt > allNames.txt

# Deleting temporary file
 rm fileNames.txt


# there will be a .txt file named exceptions.txt
# it will have the full file names for the DICOM
# exceptions (put in manually)

# appending exception file names to overall list
#cat exceptions.txt >> allNames.txt

# now, allNames.txt has all the file names we will be using

while read line; do
# reading each line and converting the files from DICOM to MINC
#echo $line
dcm2mnc -dname '' --verbose ${DICOM_directory}/${line} $MINC_directory
done < allNames.txt

rm allNames.txt

```