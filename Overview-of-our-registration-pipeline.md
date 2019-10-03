We image whole brains using a [resonant-scanning serial-section 2-photon](https://github.com/BaselLaserMouse/BakingTray). 
We use the Allen atlas template brain as a registration target. 
The Allen template brain is an average of hundreds of brains imaged with serial-section 2p.
For each sample we perform the registration in both directions:
* The sample brain is registered _to_ the Allen template brain so that annotated features from many brains, such as traced cells, can all be overlaid together in the Allen space. Note that doing this requires an inverse transform to be calculated. 
This is because the Sample→Atlas registration produces the transform parameters that go _from_ the Allen template _to_ the sample. 
To register annotated points to the Allen template we therefore calculate the inverse of this transform. 
* The Allen template is registered _to_ the sample. This makes determining the location of traced cells and so on more direct as no inverse transform is needed. 

The above approaches produce similar results but we calculate both so the user has greater flexibility in their workflow. Below is a summary of how the registration operates.



### Step One: registration to the Allen template
We first downsample the brain to to 25 μm cubic voxels and then perform the above registrations using the Allen template.
We do this with [Elastix](https://github.com/SuperElastix/elastix/wiki/What-is-elastix) using previously published parameters from the [Osten Lab](https://idisco.info/clearmap-2/). 
The parameters we use conduct an rigid affine transformation followed by a non-rigid ("warping") transformation. 
Shown below from left to right are: before registration, after affine, after affine + warping:
<img src="https://raw.githubusercontent.com/wiki/BaselLaserMouse/ara_tools/images/RegSchematicAssembled.png" />
This two step process is the standard way of handling registrations problems of this sort. 

The registration commands are trivial nevertheless are automated using our MATLAB tool, [ARAregister](https://github.com/BaselLaserMouse/ara_tools/wiki/Example-1-basic-registering). 
The Margrie lab have a similar tool, [aMAP](https://github.com/SainsburyWellcomeCentre/aMAP/wiki), which performs equivalent operations using [NiftyReg](http://cmictig.cs.ucl.ac.uk/wiki/index.php/NiftyReg) instead of Elastix. 


### Step Two: check registration accuracy
Registration accuracy must always be confirmed visually. 
For example, the registration of the sample to the atlas is saved in a directory called `sample2ARA`.
This contains all the registration log files and a `result.1.tiff` file that is the downsampled sample brain transformed into the Allen space. 
The registration is successful if this transformed brain overlaps well with the template. 
Determining this is not straightforward as there are many degrees of freedom and so many ways the registration could fail. 
Whilst we know that the NiftyReg-based aMAP performs [at least as well as human raters](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC4941048/) in a brain segmentation task, there remains no way of ensuring that any given registration is of adequate quality. 

To assess registration quality we overlay the sample and template volumes as a red/green overlay and explored the volume using three linked orthogonal views in [Lasagna](https://github.com/raacampbell/lasagna):
<img src="https://github.com/BaselLaserMouse/ara_tools/wiki/images/LasagnaRegExample.png" />
Registration is rarely *perfect* throughout but is typically very good for samples that are not damaged. 
We only exclude samples that register poorly in areas where we have annotated data. 
Modifying the registration parameters to allow for more non-rigid deformation tends to result in peculiar over-fitting. 

If the user also generated annotated points, the points transformed into the Allen space will be present as CSV files in the `sample2ARA` directory. 


### Examples
See [Example 1](https://github.com/SainsburyWellcomeCentre/ara_tools/wiki/Example-1-basic-registering) describing how to perform basic registration and for more information on file formats, etc. 