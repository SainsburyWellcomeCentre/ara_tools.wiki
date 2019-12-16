## Registration
The bulk of the code in the registration functions is error checking, house-keeping, etc, to automatically find what to register and place it in the correct directory. 
The user therefore can run the whole thing with just one command.
* Automatically finds ARA template from a location defined in a settings file 
([aratools.rescaleAllSparsePoints](https://github.com/SainsburyWellcomeCentre/ara_tools/blob/master/code/%2Baratools/rescaleAllSparsePoints.m)).
* Re-scale the coordinates ("sparse points") of somata, electrode tracks, traced neurons, etc, to the ARA .
* Register of ARA to Sample ([ARAregister](https://github.com/SainsburyWellcomeCentre/ara_tools/blob/master/code/atlas_utils/ARAregister.m)).
* Register Sample to ARA ([ARAregister](https://github.com/SainsburyWellcomeCentre/ara_tools/blob/master/code/atlas_utils/ARAregister.m)).
* Calculate the inverse of Sample to ARA and use this transform sparse points into ARA space ([ARAregister](https://github.com/SainsburyWellcomeCentre/ara_tools/blob/master/code/atlas_utils/ARAregister.m)). The transform along can be done by [invertExportedSparseFiles](https://github.com/SainsburyWellcomeCentre/ara_tools/blob/master/code/atlas_utils/invertExportedSparseFiles.m)/
* [atlasInSampleSpace](https://github.com/SainsburyWellcomeCentre/ara_tools/blob/master/code/atlas_utils/atlasInSampleSpace.m) returns the ARA index image transformed into the sample space.
* ARAregister writes a log file to the registration directory to indicate which channel was registered (more log information is now needed). 
 

## Visualisation/Analysis
* [pointsInARA](https://github.com/SainsburyWellcomeCentre/ara_tools/blob/master/code/data_points_utils/pointsInARA.m) returns the brain area associated with each sparse point. This produces a somewhat over-complicated data structure. 
* Function to [find borders of areas in ARA](https://github.com/SainsburyWellcomeCentre/ara_tools/blob/master/code/%2Baratools/%2BprojectAtlas/createBoundaries.m) and save to disk as vectors. 
* Then various functions for [visualising ARA borders](https://github.com/SainsburyWellcomeCentre/ara_tools/wiki/Brain-area-projection-plots) based on the above. 

## Legacy/Specific to Han single-cell paper
* Automatic processing of all traced cells via an [analysis_log.csv](https://github.com/SainsburyWellcomeCentre/ara_tools/wiki/Setup) file.
* Implements a class ([xylem](https://github.com/SainsburyWellcomeCentre/ara_tools/tree/master/code/data_points_utils/%40xylem) for handling traced neurite tree structures in the Allen space. 

## Dependencies
In order to work with ara_tools the user (may) need to run directly the following functions found elsewhere.
* [downsamppleAllChannels](https://github.com/SainsburyWellcomeCentre/StitchIt/blob/master/code/stitchedStackManipulation/downsampleAllChannels.m) in StitchIt.
* [allenAPI](https://github.com/SainsburyWellcomeCentre/AllenBrainAPI) has function for downloading the brain area JSON (which is a tree structure) from Allen via their API, returning parents and children of particular brain areas, converting between brain area names and IDs, and also (less important for us here) some tools for downloading raw data via the API. Some of this exists in the [Lasagna](https://github.com/SainsburyWellcomeCentre/lasagna) [ARA explorer](https://github.com/SainsburyWellcomeCentre/lasagna/blob/master/lasagna/plugins/ara/ara_explorer_plugin.py) via the [tree class](https://github.com/SainsburyWellcomeCentre/lasagna/tree/master/lasagna/tree).
* [MelastiX](https://github.com/raacampbell/matlab_elastix) wraps the Elastix command line. i.e. this is somewhat like a basic version of [SimpleElastix](https://github.com/SuperElastix/SimpleElastix). The most notable thing is that it provides a command for inverting a transform, which is annoying to figure out. In SimpleElastix this is done [like this](https://github.com/SuperElastix/SimpleElastix/issues/184). 

## To Do
Things that should be added or modified (either in ARA Tools or in some re-write of it):
* The `downsampledStacks_25/sampleToARA` folder system is too restrictive. We should be able to have multiple registrations: different channels, combinations of channels, filtered data, sub-regions of brain, etc. Something that might work is:
```
downsampledStacks_25/sampleToARA/chan_01_hXjs8s
downsampledStacks_25/sampleToARA/chan_01_j3dKJH
downsampledStacks_25/sampleToARA/chan_02_PyOP78
``` 
Where the random characters are a hash generated from log file located in the registration directory. 
The log file will contain all information related to what the registration is, and so is certain to be unique. 


* We should have the option to register at 25 microns and apply to the 10 micron atlas. 
* Automatic generation of figures that illustrate the registration quality. Display as web page, Jupyter notebook, MATLAB notebook, or even TeX. 