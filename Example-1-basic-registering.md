## Usage example one: registering your brain and sparse data

We define "sparse data" as those which aren't image data, but points or lines. So the locations of somata or traced axons are sparse data.
The following usage example uses a traced neurite tree, but it should work the same way for clicked cells. 

Here we focus on registering the sparse data *to* the Allen Atlas. 
This allows us to overlay data from different samples onto the same space (the ARA [Allen Reference Atlas] space). 
For cases where you want to count bright pixels as a function of brain area, you are probably best off transforming the ARA to your sample. 
This is discussed further down in Example Three. 

The general paradigm is:

1. Downsample the full resolution stitched images to the same voxel size as the ARA (`downsampleVolumeAndData`).
2. Conduct registrations using the ARA template (average) brain and your sample (`ARAregister`)
3. Check the registration in Fiji or [Lasagna](https://github.com/raacampbell/lasagna)
4. Conduct further analysis on registered points according to your experiment.

Note that you can not register the full resolution images to the ARA space.

### Detailed instructions 
- Change to the data directory and downsample the brain and traced neurons to 25 micron voxels
in MATLAB: 
```MATLAB
>> cd  /mnt/data/TissueCyte/YunYun_SingleCells/YH121_150709/
>> downsampleVolumeAndData(2,25,'sparsedata/YH121_150712_150923.mat')
```
The first time the function is run, it will create the resampled volume if possible. If the resampled volume
is already found, it is not over-written unless the user asks for it (```help downsampleVolumeAndData```). Furthermore,
you may run: ```downsampleVolumeAndData(2,25)``` to have it downsample only the volume and not the raw data. 
You can also give the path to a clicked cell .yml file and the above should work. See also ```refreshAllSparsePoints```

- Check that the above worked by visualising the neuron tree overlaid onto the sample brain. 
You can do this with [lasagna](https://github.com/raacampbell/lasagna) if you can face the annoyance of setting it up (sorry)
or are running on an analysis machine in the Mrsic-Flogel lab, where it's already set up.
```bash
$ cd  /mnt/data/TissueCyte/YunYun_SingleCells/YH121_150709/downsampled
$ lasagna -im dsYH121_25_25_02.mhd -T YH121_150712_150923_tree_01.csv
```

- Conduct image registrations. 
You can now use the ```ARAregister``` function to register: a) the ARA *to* the sample; 
b) the sample *to* the ARA; c) the inverse transform of the sample to ARA; d) use (c) to 
transform the sparse data (neurite tree) to the ARA space. To do all that, simply run:

```MATLAB
>> ARAregister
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

- You will now want to check the registration quality. This is possible in Fiji if you do ```File > Import > MHD/MHA```
You can also use [Lasagna](https://github.com/raacampbell/lasagna) or check out [Mango](http://ric.uthscsa.edu/mango/index.html).