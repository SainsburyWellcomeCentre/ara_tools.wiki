# ARA Tools

### What is ARA Tools?
This this package was originally written to register traced neurons imaged with serial section microscopy to the Allen Atlas. 
It uses Elastix for the registration. 
The code wasn't written with flexibility in mind and is currently being re-organised to remedy this. 
For an overview [see here](https://github.com/BaselLaserMouse/ara_tools/wiki/Overview-of-our-registration-pipeline).

### Quick registration without all the extras
It's still worth reading through the instructions below, but if all you want to want to do is register a brain to the Allen template then all you really need to do is produce a suitable downsampled file and then run the elastix command at the system prompt using the parameter files [found here](https://github.com/SainsburyWellcomeCentre/ara_tools/tree/master/elastix_params).
You can use the `downsampleAllChannels` ([found here](https://github.com/SainsburyWellcomeCentre/StitchIt/blob/master/code/stitchedStackManipulation/downsampleAllChannels.m)) to generate the downsampled volumes. 
That command will produce a range of downsampled stacks with different voxel sizes. 
You can choose which voxel size to use by editing the settings file in `~/.defaultSettings_ARAtools.yml`. 
You will need an atlas of the same voxel size as the sample.
We use 25 microns for most things. 
See the [README](https://github.com/SainsburyWellcomeCentre/ara_tools/wiki/Find-the-ARA) for downloading the ARA template. 
See the help of the elastix command for how to run the registration. 
Use Fiji or [Lasagna](https://github.com/raacampbell/lasagna) to visualise the results. 
In Fiji, use the [Orthogonal Views](https://imagej.net/Z-functions) command to explore the volume.



### Registration to the atlas and toolbox set up
This is the more detailed documentation for ARA Tools. 
The following four links describe how to set up the tools and use them to perform registrations and determine in which brain area each point (clicked neurons or traced cells) belongs. 

* [Setup notes for registering brains to the Atlas](https://github.com/BaselLaserMouse/ara_tools/wiki/Setup) - Read this if you want to register your data to the Allen Reference Atlas. It describes the steps you'll need to take to set up the tools and organise your data.
* [Example 1: basic registering](https://github.com/BaselLaserMouse/ara_tools/wiki/Example-1-basic-registering): Register a brain and traced cells or clicked points to the atlas. 
* [Example 2: determining the brain area associated with each sparse point](https://github.com/BaselLaserMouse/ara_tools/wiki/Example-2-sparse-points-in-ARA)
* [Example 3: registering the ARA *to* the sample](https://github.com/BaselLaserMouse/ara_tools/wiki/Example-3-ARA2sample): This shows how to do the reverse registration and describes why you might wang to do that. 


### Making nice plots

* [Projecting the atlas and making pretty plots](https://github.com/BaselLaserMouse/ara_tools/wiki/Brain-area-projection-plots)

### Notes on orientation

#### Atlas
The atlas is a 3D matrix with the three dimensions being respectively: 

* 1 = the dorso-ventral axis
* 2 = the medio-lateral axis
* 3 = the anterio-posterior axis

Therefore:

* `atlas(n,:,:)` returns a slice on the transverse plane
* `atlas(:,n,:)` returns a slice on the sagital plane
* `atlas(:,:,n)` returns a slice on the coronal plane

#### Rois, cells and points

TODO: but basically the same as the atlas.

### FAQ
[FAQ](FAQ)
