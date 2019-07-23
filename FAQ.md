# Frequently Asked Questions

**Q** _The registration of the atlas to the sample (ARA2sample) contains the template brain in the sample space. How do I get the atlas volume into the sample space?_

**A** The easiest way to do this is as follows:
  1) Go to the ARA2sample directory and make a new directory called `atlas_reg` (or whatever).
  2) Copy the `TransformParameters.X.txt` files (where X is a number, there might be more than one) in the `atlas_reg` folder and `cd` to it
  3) Edit each of the `TransformParameters.X.txt` and change `(FinalBSplineInterpolationOrder 3)` to `(FinalBSplineInterpolationOrder 0)`
  4) Run: `transformix -in /path/to/atlas.mhd -out .  -tp ./TransformParameters.X.txt` where X is the maximum value you have
  5) That will produce a deformed atlas in the directory you made, with some caveat ([see issue](https://github.com/SuperElastix/SimpleElastix/issues/205)).

**Q** _`ARAregister` doesn't quite do what I want. e.g. I'd like to register the Allen template to an MRI atlas. How do I do that?_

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