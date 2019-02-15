We image whole brains using a [resonant-scanning serial-section 2-photon](https://github.com/BaselLaserMouse/BakingTray). 
Each sample brain is registered _to_ the Allen template brain so that annotated features, such as traced cells, can all be overlaid together in the Allen space.
Our workflow is as follows:


### Step One: registration to the Allen template
We first downsample to to 25 μm voxels and then register the brain _to_ the Allen template.
We do this with [Elastix](https://github.com/SuperElastix/elastix/wiki/What-is-elastix) using previously published parameters from the [Osten Lab](https://idisco.info/clearmap-2/). 
The parameters we use conduct an rigid affine transformation followed by a non-rigid ("warping") transformation. 
We conduct two registrations:
1) Sample→Atlas
2) inverse(Sample→Atlas)

Registration (1) is used to transform the sample brain into the Allen space. 
Registration (2) is used to transform annotated points (such as traced cells) into the Allen space. 
The second step is necessary because, counter-intuitively, the transform parameters produced by Registration (1) go from the template to the sample. 
Any annotated points are registered to the Allen space at this point.

The registration commands are trivial but are nevertheless automated using our MATLAB tool [ARAregister](https://github.com/BaselLaserMouse/ara_tools/wiki/Example-1-basic-registering). The Margrie lab have a similar tool, [aMAP](https://github.com/SainsburyWellcomeCentre/aMAP/wiki), which performs equivalent operations using [NiftyReg](http://cmictig.cs.ucl.ac.uk/wiki/index.php/NiftyReg) instead of Elastix. 

 
### Step Two: check registration accuracy
Registration accuracy must always be confirmed visually. 
Whilst we know that the NiftyReg-based aMAP performs [at least as well as human raters](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC4941048/) in a brain segmentation task, there remains no way of ensuring that any given registration is of adequate quality. 

To assess registration quality we overlaid the sample and template volumes as a red/green overlay and explored the volume using three linked orthogonal views:

<img src="https://github.com/BaselLaserMouse/ara_tools/wiki/images/LasagnaRegExample.png" />

Samples are rarely perfectly registered throughout but we only exclude samples that register poorly in areas where we have annotated data. 
Modifying the registration parameters to allow for more non-rigid deformation tends to result in peculiar over-fitting. 
