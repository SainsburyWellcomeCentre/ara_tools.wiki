# ARA Tools

### Registration to the atlas and toolbox set up
This is the more detailed documentation for ARA Tools. 
The following four links describe how to set up the tools and use them to perform registrations and determine in which brain area each point (clicked neurons or traced cells) belongs. 

* [Setup notes for registering brains to the Atlas](https://github.com/BaselLaserMouse/ara_tools/wiki/Setup) - Read this if you want tor register your data to the Allen Reference Atlas. It describes the steps you'll need to take to set up the tools and organise your data.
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
