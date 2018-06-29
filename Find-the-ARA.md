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

## Get ISH data

Same for ISH data. You can use url like that:
`api.brain-map.org/grid_data/download/79556662?include=energy,density,intensity` 

The number of the experiment can be found by querying the database directly:
`http://api.brain-map.org/api/v2/data/query.xml?criteria=%20model::SectionDataSet,%20rma::criteria,[failed$eq%27false%27],products[abbreviation$eq%27Mouse%27],plane_of_section[name$eq%27coronal%27],genes[acronym$eq%27Calb2%27]`

Then the downloaded pictures are in 200um voxel. To make them 25um and reshape in the lasagna order, I use simpleitk:
```
import SimpleITK
for what in ['density', 'energy', 'intensity']:
    original_im =  SimpleITK.ReadImage('/home/blota/Downloads/Calb2_P56_coronal_79556662_200um/%s.mhd' % what)
    proper_orientation = SimpleITK.PermuteAxes(original_im, [2,1,0])
    start_at_posterior = SimpleITK.Flip(proper_orientation, [False, False, True])
    upsample = SimpleITK.Expand(start_at_posterior, [int(200/25)]*3, SimpleITK.sitkGaussian)
    SimpleITK.WriteImage(upsample, '/home/blota/Downloads/calb2_%s.mhd' % what)
```
