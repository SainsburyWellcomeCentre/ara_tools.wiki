# Frequently Asked Questions

**Q** _The registration of the atlas to the sample (ARA2sample) contains the template brain in the sample space. How do I get the atlas volume into the sample space?_

**A** The easiest way to do this is as follows:
  1) Go to the ARA2sample directory and make a new directory called atlas_reg (or whatever).
  2) Run: `transformix -in /path/to/atlas.mhd -out ./atlas_reg  -tp
./TransformParameters.0.txt`
  3) That will produce a deformed atlas in the directory you made.