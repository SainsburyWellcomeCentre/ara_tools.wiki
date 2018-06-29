# Find the ARA

## Download
Finding how to download the ARA is not obvious. Today (19/05/2018) I found some annotation here:
- [http://api.brain-map.org/api/v2/structure_graph_download/1.json](http://api.brain-map.org/api/v2/structure_graph_download/1.json)
and the rest there:
- [http://download.alleninstitute.org/informatics-archive/current-release/mouse_ccf/annotation/](http://download.alleninstitute.org/informatics-archive/current-release/mouse_ccf/annotation/)

Both of the link came somehow when I was randomly exploring the API documentation ([this page](http://help.brain-map.org/display/api/Downloading+an+Ontology%27s+Structure+Graph) for instance).

## Reshape

The downloads are mostly `nrrd` files and most of the code is expecting `mhd` files. The orientation might also be different from what we want. The simplest for me was to use python `SimpleItK` (which was in my lasagna environment).

```
import SimpleITK
original_im =  SimpleITK.ReadImage('/home/blota/Downloads/annotation_25.nrrd')
proper_orientation = SimpleITK.PermuteAxes(original_im, [2,1,0])
start_at_posterior = SimpleITK.Flip(proper_orientation, [False, False, True])
SimpleITK.WriteImage(start_at_posterior, '/home/blota/Downloads/annotation_25.mhd')
```

Note that trying the same quickly in `Fiji` produced a `mhd` with unexpected values (one area being 312782560).

## Get connectivity data

If you want some data from the allen connectivity atlas, they can be downloaded using this kind of URL:

`http://api.brain-map.org/grid_data/download_file/287495026??image=projection_density&resolution=25`

The output is directly registered to the ARA