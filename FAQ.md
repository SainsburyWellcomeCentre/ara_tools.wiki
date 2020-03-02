# Frequently Asked Questions

**Q** _The registration of the atlas to the sample (ARA2sample) contains the template brain in the sample space. How do I get the atlas volume into the sample space?_

**A** The easiest way to do this is as follows:
  1) Go to the ARA2sample directory and make a new directory called `atlas_reg` (or whatever).
  2) Copy the `TransformParameters.X.txt` files (where X is a number, there might be more than one) in the `atlas_reg` folder and `cd` to it
  3) Edit each of the `TransformParameters.X.txt` and change `(FinalBSplineInterpolationOrder 3)` to `(FinalBSplineInterpolationOrder 0)`
  4) Run: `transformix -in /path/to/atlas.mhd -out .  -tp ./TransformParameters.X.txt` where X is the maximum value you have
  5) That will produce a deformed atlas in the directory you made, with some caveat ([see issue](https://github.com/SuperElastix/SimpleElastix/issues/205)).

**Q** I'd like to register the Allen template to an MRI atlas. How do I do that?_

**A** Your best bet is to use [Elastix](https://github.com/SuperElastix/elastix/) directly.
Either [from the system command line](https://github.com/SuperElastix/elastix/wiki) or via [MelastiX](https://github.com/raacampbell/) (which is what ARA_tools does). 
You can also check out [SuperElastix](https://github.com/SuperElastix/SuperElastix-Documentation) if you want to try doing this in Python. 
There are different registration suites too, but those are beyond the scope of this FAQ. 
e.g.


```
$ elastix -m myMovingImage.mhd -f myFixedImage.mhd -p 01_ARA_affine.txt 02_ARA_bspline.txt -out ./
```
You could try using TIFFs. If that doesn't work, convert to mhd with `mhd_write` in MATLAB. 
Fiji also might have a converter.

**Q** I registered channel 2, can I use the resulting Elastix parameters register channel 3?

**A** You can use transformix at the command line to do that (see also answer above). 
This will be very quick (a few seconds) e.g.
```
$ pwd                                      
/mnt/data/BakingTrayStacks/FM_mar156/downsampledStacks_25                                                        
kiosk@joiner:/mnt/data/BakingTrayStacks/FM_mar156/downsampledStacks_25$ ls -l                                    
total 232088                                                                                                     
drwxrwx---+ 1 kiosk users       588 Jan 28 23:32 ARA2sample                                                      
-rw-rw----  1 kiosk users 118823174 Jan 28 23:05 dsFM_mar156_200127_105908_25_25_02.tif                          
-rw-rw----  1 kiosk users       277 Jan 28 23:05 dsFM_mar156_200127_105908_25_25_02.txt                          
-rw-rw----  1 kiosk users 118823174 Jan 28 23:09 dsFM_mar156_200127_105908_25_25_03.tif                          
-rw-rw----  1 kiosk users       277 Jan 28 23:09 dsFM_mar156_200127_105908_25_25_03.txt                          
drwxrwx---+ 1 kiosk users       612 Jan 28 23:49 sample2ARA
$ mkdir sample2ARA_ch3/
$ transformix -in dsFM_mar156_200127_105908_25_25_03.tif -out sample2ARA_ch3/ -tp sample2ARA/TransformParameters.0.txt
```


**Q** _The registration is bad, how can I improve it?_
**A** If your brain is heavily deformed or damaged then possibly the registration is doing the best it can. Otherwise, here are some suggestions to help debug:

* Look at the result of the affine transform. Does it look plausible or is it really far off?
* Do you have a very large quantity of fluorescent labelling in the image you are trying to register? Can you use a background channel instead?
* Try heavily median filtering the sample image (there is an option to do this currently [Jan 2020] in `dev` branch).
* Look at the histogram of the sample image. An offset from zero probably doesn't matter but if you have a really huge range of values and it's very, very, skewed it might matter. e.g. if 99% of values are under 1k gray values but you have a handful over 10k or 20k then try re-scaling the histogram so that the range goes from 0 to 1000. 
* Alternatively, if your histogram occupies a very tiny range of values you could try expanding it. 
* Do the above image manipulations in MATLAB. Fiji does some weird things when saving images which Elastix does not like. Use `aratools.loadTiffStack` and `aratools.save3Dtiff`. 