## Usage example two: determining location of sparse points in the ARA

** NOTE ** the following is partly legacy information and will be revised. 
Please see `help pointsInARA` for a basic example of extracting brain area from a sparse data set.

Here we will determine the location (the brain area) of each clicked point in the ARA. 
In this case we are working with nodes in a traced neurite tree, but it could equally be cell body locations. 

- First of all we ```cd``` to the project directory and then we load the 25 micron atlas. 

```MATLAB
>> cd ~/tvtoucan/Mrsic-Flogel/hanyu/
>> aratools.cacheAtlasToWorkSpace(25) %select 25 micron atlas

Found 2 atlas files in ~/tvtoucan/Mrsic-Flogel/ReferenceAtlas/ARA_CCFv3/ARA_25_micron_mhd.
Please choose one:
1. atlas.mhd
2. atlas_smooth_1.mhd
? 1
Using atlas.mhd
Loading ~/data_path/Mrsic-Flogel/ReferenceAtlas/ARA_CCFv3/ARA_25_micron_mhd/atlas.mhd
Placing atlas in variable LOADED_ARA in base workspace
```

Note how the command ```aratools.cacheAtlasToWorkSpace``` asked us to chose interactively between the 
smoothed and non-smoothed versions of the atlas. If only one 25 micron atlas were available, 
this would have been loaded non-interactively. 


We now use the command ```pointsInARA``` to determine the location of each sparse
data point in the ARA. This is possible only we have already registered the 
sparse points to the atlas, as shown in Example One. The following command is also called 
from the project root directory and works in batch mode, processing all samples listed
in the csv file. The input argument tells it where the downsampled data reside. 

```MATLAB
pointsInARA('downsampled/sample2ARA') %this does batch mode
```

The batch mode saves a .mat file in each sample2ARA directory that contains .csv sparse data files.

- What next?
If you're working with cell locations, these are the files you need. If you are working with trees 
you can get back the locations of the leaves using the getLeavesInARA function. You can loop through 
all the samples by doing doing:

```MATLAB
cd ~/tvtoucan/Mrsic-Flogel/hanyu
data=aratools.sparse.processTreeData('downsampled/sample2ARA');
X=xylem(data);
```

- The last step creates a xylem object that allows you to work with data. e.g. plot it by doing ```pointsByAreaPlot(X)``` (from the single_cell_trace_analysis repo) In each structure, the first index is the cell body and the rest are leaves. This function returns the statistics used to make the plot as a structure.  
- see ```overlayCellOnARA``` to add the cell to the brain projections. 

- If you have already run ```aratools.sparse.processTreeData``` and wish to recompute the tree assignments for a different atlas,
e.g. to look at the smoothed atlas, 
You should re-run aratools.cacheAtlasToWorkSpace, load the new atlas, then run:

```MATLAB
dataSmoothed=aratools.sparse.processTreeData('downsampled/sample2ARA','useCachedAtlas',true);
```