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
* [Finding borders of areas in ARA](https://github.com/SainsburyWellcomeCentre/ara_tools/blob/master/code/%2Baratools/%2BprojectAtlas/createBoundaries.m)
* Various functions for [visualising ARA borders](https://github.com/SainsburyWellcomeCentre/ara_tools/wiki/Brain-area-projection-plots)
* 

## Legacy/Specific to Han single-cell paper
* Automatic processing of all traced cells via an [analysis_log.csv](https://github.com/SainsburyWellcomeCentre/ara_tools/wiki/Setup) file.
* Implements a class ([xylem](https://github.com/SainsburyWellcomeCentre/ara_tools/tree/master/code/data_points_utils/%40xylem) for handling traced neurite tree structures in the Allen space. 

## Dependencies
In order to work with ara_tools the user (may) need to run directly the following functions found elsewhere.
* [downsamppleAllChannels](https://github.com/SainsburyWellcomeCentre/StitchIt/blob/master/code/stitchedStackManipulation/downsampleAllChannels.m) in StitchIt
