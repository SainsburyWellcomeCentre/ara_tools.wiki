We image whole brains using a [resonant-scanning serial-section 2-photon](https://github.com/BaselLaserMouse/BakingTray). 
Each sample brain is registered _to_ the Allen template brain so that annotated features, such as traced cells, can all be overlaid together in the Allen space.
Our workflow is as follows:


### Step One: registration to the Allen template
We first downsample to to 25 μm voxels and then register the brain _to_ the Allen template.
We do this with [Elastix](https://github.com/SuperElastix/elastix/wiki/What-is-elastix) using previously published parameters from the [Osten Lab](https://idisco.info/clearmap-2/). 
The parameters we use conduct an rigid affine transformation followed by a non-rigid ("warping") transformation. 
Shown below from left to right are: before registration, after affine, after affine + warping:
<img src="https://raw.githubusercontent.com/wiki/BaselLaserMouse/ara_tools/images/RegSchematicAssembled.png" />

The Sample→Atlas registration produces the transform parameters that go _from_ the Allen template _to_ the sample. 
To register annotated points to the Allen template we therefore calculate the inverse of this transform. 

The registration commands are trivial but are nevertheless automated using our MATLAB tool, [ARAregister](https://github.com/BaselLaserMouse/ara_tools/wiki/Example-1-basic-registering). The Margrie lab have a similar tool, [aMAP](https://github.com/SainsburyWellcomeCentre/aMAP/wiki), which performs equivalent operations using [NiftyReg](http://cmictig.cs.ucl.ac.uk/wiki/index.php/NiftyReg) instead of Elastix. 

 
### Step Two: check registration accuracy
Registration accuracy must always be confirmed visually. 
Whilst we know that the NiftyReg-based aMAP performs [at least as well as human raters](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC4941048/) in a brain segmentation task, there remains no way of ensuring that any given registration is of adequate quality. 

To assess registration quality we overlaid the sample and template volumes as a red/green overlay and explored the volume using three linked orthogonal views in [Lasagna](https://github.com/raacampbell/lasagna):

<img src="https://github.com/BaselLaserMouse/ara_tools/wiki/images/LasagnaRegExample.png" />

Registration is rarely perfect throughout but we only exclude samples that register poorly in areas where we have annotated data. 
Modifying the registration parameters to allow for more non-rigid deformation tends to result in peculiar over-fitting. 
Brains that are damaged or very deformed can never be perfectly registered to the template. 
