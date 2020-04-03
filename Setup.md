
For a full set up (warping cells, etc) you will need to do the following:

1. Run the command downsampleVolumeAndData with no input arguments. This will create
a hidden preferences file in your home directory. This file is called `.defaultSettings_ARAtools.yml`
and it can be modified in a text editor. Use double quotes around path names on Windows or the yaml reader will get grumpy with the colon in the path.  
2. You will need to modify the araDir setting so that it points to the directory containing the
Allen reference brains. Say your directory is called `/ReferenceAtlas/ARA_CCFv3/`, it should contain within it sub-directories with the reference atlas in different formats or sizes. (You can download the [25 micron MHD and TIFF format here](
https://www.dropbox.com/s/53oadak94h9y4za/ara_25_micron.tar.gz?dl=1))
```bash
$ ls -l ~/lab_server/Mrsic-Flogel/ReferenceAtlas/ARA_CCFv3/
total 150664
drwxr-xr-x 1 rob rob       106 Sep  9 17:05 ARA_10_micron_mhd
drwxr-xr-x 1 rob rob        68 Sep  2 11:05 ARA_10_micron_nrrd
drwxr-xr-x 1 rob rob       130 Sep 24 12:05 ARA_25_micron_mhd
drwxr-xr-x 1 rob rob        92 Sep 24 12:05 ARA_25_micron_nrrd
```

In those directories you will see something like this:
```bash
$ ls -l ~/lab_server/Data/Mrsic-Flogel/ReferenceAtlas/ARA_CCFv3/ARA_25_micron_mhd/
total 452500
-rwxrwxrwx 1 rob rob     23224 Nov 13  2015 areaNames.mat
-rwxrwxrwx 1 rob rob       168 Sep  9  2015 atlas.mhd
-rwxrwxrwx 1 rob rob 308183040 Sep  9  2015 atlas.raw
-rwxrwxrwx 1 rob rob       179 Okt  6 14:52 atlas_smooth_1.mhd
-rwxrwxrwx 1 rob rob 308183040 Okt  6 14:52 atlas_smooth_1.raw
-rwxrwxrwx 1 rob rob     27741 Nov 13  2015 flattened.mat
-rwxrwxrwx 1 rob rob    592604 Aug 21  2015 labels.json
drwxrwxrwx 2 rob rob         0 Jun  6 23:21 outlines
-rwxrwxrwx 1 rob rob       177 Sep  8  2015 template.mhd
-rwxrwxrwx 1 rob rob 154091520 Sep  8  2015 template.raw
```

The atlas and template volumes are in the files with the extensions mhd and raw. 
The mhd file is a text file that describes the data in the raw file, which is the binary. 
The `atlas.mhd` file is the original ARA. If you see an `atlas_smooth_1.mhd`, that is a smoothed
version of the atlas to get rid of some weird high-frequency artifacts that occur from one coronal 
section to the next. The smoothed version was made in-house and we suggest using it in place of the 
original ARA. 





## Directory structure
The following instructions are **only** relevant if you are trying to work with traced cell data from Han 2017. 
In this case you will probably also want to work with the [final legacy commit](https://github.com/SainsburyWellcomeCentre/ara_tools/releases/tag/finalLegacyCommit) of this repo. 
All other users can ignore the instructions below. 
The following is relevant if you have traces or cells you want to register to the atlas. 
These are known "sparse data". 
The toolbox was written with traced neurons in mind and a lot of stuff is rather hard-coded with that mind, unfortunately. 
If you have no sparse data, then you can ignore this bit. 

You will need your data arranged in a standard manner for the code to work. 
Put traced neurons or clicked cells in ```EXP_ROOT/sparsedata```. This directory should contain either one .mat file corresponding to a traced neuron or one .yml corresponding to clicked cells. 
Any backups of those data should be in ```EXP_ROOT/sparsedata/bak```. 
Do not do: ```EXP_ROOT/sparsedata/myData.mat```,  ```EXP_ROOT/sparsedata/myData_backup1.mat```, ```EXP_ROOT/sparsedata/myData_backup2.mat```, etc...
If you are working with traced cells, name your traced cell in this form: ```XY123_traced_cells.mat``` 
i.e. The file name must contain the string ```_traced_cells```.  
Of you are working with cell locations name your cell location file: ```XY123_point_data.yml``` 
i.e. The file name must contain the string ```point_data```.

Once a cell has been traced (or neurons counted) you will need to create a "details" YML file to in the sparsedata directory. 
This file serves as a simple database entry that is used by other functions to find cells by an ID. 
There are examples of what these yml files should look like in the exampleData directory of this repository. 

At this point you should have a directory structure that looks like this:
```
PROJECT_ROOT/XYZ_001/downsampled/
PROJECT_ROOT/XYZ_001/stitchedImages_100/
PROJECT_ROOT/XYZ_001/[OTHER STUFF]
PROJECT_ROOT/XYZ_002/downsampled/
PROJECT_ROOT/XYZ_002/stitchedImages_100/
PROJECT_ROOT/XYZ_002/[OTHER STUFF]
PROJECT_ROOT/XYZ_006/downsampled/
PROJECT_ROOT/XYZ_006/stitchedImages_100/
PROJECT_ROOT/XYZ_006/[OTHER STUFF]
```
So each sample is in its own directory and all these directories are arranged the same way. 

The final thing you need is a text file that tells the analysis functions in which directories to look for data. 
This should be called:

```
PROJECT_ROOT/analysis_log.csv
```

Cunningly, it is not comma-separated (as the extension suggests) but "|" separated. The format of the file should be:
```
DIRECTORY_NAME|USE/NOT_USE [bool]|notes
```

e.g.
```
YH76|0|tissue damage. multi cell. 2nd tier.
YH79|0|multi-cell, with some attempt made to trace, but incomplete. 2nd tier.
YH82|0|multi-cell, with weak label. 2nd tier.
YH83|1|traced.
YH84|1|flip and regenerate downsampled tree [CONVERTED _01]
YH87|0|sparse cre, but otherwise unknown status. take a look.
YH88|0|sparse cre, but otherwise unknown status. take a look.
YH90|0|sparse cre, but otherwise unknown status. take a look.
```

Note that your directories only need to *start* with the above strings. So a directory called "YH260_160606" is matched by "YH260" in the 
analysis_log.csv file. 

After all that, you should be good to go. You can now do amazing magical things such as:

```
>> returnTV_DataDirNames

ans = 

  Columns 1 through 10

    'YH102_150615'    'YH121_150707'    'YH124_150713'  
```

and

```
>> S=aratools.utils.returnSparseDataSummary

S = 

1x34 struct array with fields:

    animal
    sparseDataType
    notes
    traces
    dataDir
    processed
    animNotes

>> S(1)

ans = 

            animal: 'YH83'
    sparseDataType: 'traced cells'
             notes: 'One cell.'
            traces: [1x1 struct]
           dataDir: 'YH83_150505'
         processed: 1
         animNotes: 'traced.'

>> S(1).traces

ans = 

                cellNum: 1
                 cellID: 'YH83_01'
    excludeFromAnalysis: 0
        localIncomplete: 0
                 flipDV: 0
                  notes: 'Traced.'

```

As you can see, at this point ARA_Tools is capable of accessing your sparse data and any meta-data you created in the ```details.yml``` files. 
You're now ready to do useful stuff.