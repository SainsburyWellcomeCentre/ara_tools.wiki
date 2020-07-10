## Usage example one: registering your brain and sparse data

We define "sparse data" as those which aren't image data, but points or lines. So the locations of somata or traced axons are sparse data.
The following usage example uses a traced neurite tree, but it should work the same way for clicked cells. 

Here we focus on registering the sparse data *to* the Allen Atlas. 
This allows us to overlay data from different samples onto the same space (the ARA [Allen Reference Atlas] space). 
For cases where you want to count bright pixels as a function of brain area, you are probably best off transforming the ARA to your sample. 
This is discussed further down in Example Three. 

The general paradigm is:

1. Downsample the full resolution stitched images to the same voxel size as the ARA.
2. Conduct registrations using the ARA template (average) brain and your sample (`ARAregister`)
3. Check the registration in Fiji or [Lasagna](https://github.com/raacampbell/lasagna)
4. Conduct further analysis on registered points according to your experiment.

Note that you can not register the full resolution images to the ARA space.


### Before you start
This guide assumes you have your data assembled using [StitchIt](https://github.com/SainsburyWellcomeCentre/StitchIt). 
All operations conducted in MATLAB require the current directory to be the sample root directory.
Within this directory you should have a sub-directory containing the brain volume downsampled to the same voxel size as the Allen Atlas. 
StitchIt automatically produces this when acquisitions end using the [downsampleAllChannels](https://github.com/SainsburyWellcomeCentre/StitchIt/blob/master/code/stitchedStackManipulation/downsampleAllChannels.m) command. 
If you have annotations, such as electrode tracks, cell locations or neurite trees, those should be located in a sub-directory called `sparsedata`. 
Data in this directory should be files containing coordinates of features of interest in the full size (not downsampled) data.
`ARA_tools` expects sparse data to be csv files where each line is a different location. 
The final three columns of each line should be `z plane`, `x coordinate in coronal plane`, `y coordinate in coronal plane`. 
You can have as many columns as you like, so long as the last three are as above. 
If you [traced features in Lasagna](https://github.com/SainsburyWellcomeCentre/lasagna/wiki/Use-case:-tracing-electrode-tracks) and saved a CSV file, then the format is correct for `ARA_tools`. 


### Detailed instructions 
- Change to the data directory and rescale the sparse data to the ARA voxel size:
in MATLAB: 
```MATLAB
>> aratools.rescaleAllSparsePoints     
Down-sampling by 5.556 in x/y and 1.250 in z
Downsampling finished. Wrote log to downsampleData_log.txt
```
The downsampled data directory now contains some electrode track files which weren't there before:
```
>> ls -l downsampledStacks_25/
total 477808
 downsampleData_log.txt
 dsAL015_190617_122619_25_25_02.tif
 dsAL015_190617_122619_25_25_02.txt
 dsAL015_190617_122619_25_25_03.tif
 dsAL015_190617_122619_25_25_03.txt
 track_01_fit.csv
 track_02_fit.csv
 track_03_fit.csv
```
**NOTE:** There were changes to `ARAtools` on 1st April 2020 that slightly alter they above directory layout. This hasn't been tested with sparse points (see [Issue 21]( https://github.com/SainsburyWellcomeCentre/ara_tools/issues/21)). If you have problems, reply to that issue. Please also see the [changelog](https://github.com/SainsburyWellcomeCentre/ara_tools/blob/master/Changelog.txt). 

- If you wish, check that the above worked by visualising the sparse data overlaid onto the sample brain using Lasagna.


- Conduct image registrations. 
You can now use the ```ARAregister``` function to register: 

a. the ARA *to* the sample; 
b. the sample *to* the ARA; 
c. the inverse transform of the sample to ARA; 
d. use (c) to transform the sparse data (e.g. cells or neurite trees) to the ARA space. To do all that, simply run:

```MATLAB
>> ARAregister
```

A sample session (registering the 25 micron atlas) looks like this:
```
>> ARAregister          

 Which volume do you want to use for registration?
1. ds_SL_1068975_200709_180100_25_25_ch03_green.tif
2. ds_SL_1068975_200709_180100_25_25_ch04_blue.tif
[1 .. 2]? 1

Running registration on volume ds_SL_1068975_200709_180100_25_25_ch03_green.tif

Loading image volumes...
Blah, blah, ...
'action'


Completed at: 2020-07-10_14-12-15

Finished

```

Now register the other channel and keep the results in a new directory whilst retaining the original registration:

```
% Running with no input arguments now does nothing apart from show what options are available:
>> ARAregister

Found the following existing registration directories:
/Volumes/data/SL_1068975/registration/reg_01__2020_07_10_a

Doing nothing!
If you wish, you may re-run ARAregister using the 'action' parameter to do one of the following:
1. DELETE existing registrations and replace all with a NEW one.
2. KEEP existing registrations but ADD a new one.
3. TIDY by DELETING all registrations apart from a named one.

% So we use the correct input arg to add a new registration:
>> ARAregister('action','keep')
Registering into new directory /Volumes/data/SL_1068975/registration/reg_02__2020_07_10_b

 Which volume do you want to use for registration?
1. ds_SL_1068975_200709_180100_25_25_ch03_green.tif
2. ds_SL_1068975_200709_180100_25_25_ch04_blue.tif
[1 .. 2]? 2

Running registration on volume ds_SL_1068975_200709_180100_25_25_ch04_blue.tif

Loading image volumes...Analysis carried out: 2020-07-10_14-15-19
...
```


Remember that you're executing all these commands from the experiment root directory. 
If you want to run a sub-set of those registrations see ```help ARAregister``` 
ARAregister produces a directory called ```downsampled``` in your experiment root directory. 
This contains the transformed images, transformed points files, transform parameters, etc. 
In general it's easier to work with the sample2ara data, where the sample has been registered to the ARA. 
Note that to produce these data, Elastix also had to calculate the inverse of this transform and use this
to transform the sparse points. 
If you are working with the ara2sample registration, the points will remain in the sample space because you will transform the Atlas volume instead. 
There isn't much code for this scenario right now.

- You will now want to check the registration quality in Lasagna or Fiji.

### If you already have the image registration
If you already have the images registered, you can register the sparse points alone by running `aratools.rescaleAllSparsePoints` then `invertExportedSparseFiles`.

With the brain registered and the sparse points registered it possible to make images like this in Lasagna.
<img src="https://github.com/BaselLaserMouse/ara_tools/wiki/images/RegisteredBrainWithElectrodeTrack.png" />

In red is the ARA template brain.
In green is a sample brain that has an electrode track marked by DiI.
There is some damage to the brain and the registration isn't great.
The track (blue points) was traced in Lasagna and then registered into the ARA space as described above.

### Which brain areas are the sparse in?
To return the list of brain areas through which the probe above traveled we can do:
```
>> aratools.cacheAtlasToWorkSpace(25); % May not be needed if already done
>> myTrack='downsampledStacks_25/sample2ARA/electrode_track_fit.csv';
>> P=pointsInARA(myTrack)
P = 
  struct with fields:
             pointsFname: 'downsampledStacks_25/sample2ARA/electrode_track_fit.csv'
           pointsDataArg: []
               voxelSize: '25'
                   atlas: [1x1 struct]
           rawSparseData: [304x3 double]
    rawSparseDataColumns: [3 2 1]
                   notes: ''
             pointsInARA: [1x1 struct]
>> structureID2name(unique(P.pointsInARA.rawSparseData.ARAindex))'
ans =
  9x1 cell array
    {'Primary visual area, layer 6a'}
    {'Field CA1'                    }
    {'dorsal hippocampal commissure'}
    {'alveus'                       }
    {'Subiculum'                    }
    {'Primary visual area, layer 4' }
    {'corpus callosum'              }
    {'Primary visual area, layer 5' }
    {'fiber tracts'                 }

```
