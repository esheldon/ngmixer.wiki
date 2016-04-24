# Using the MOF Results
This page contains examples of different ways to use the MOF results. 

In general, you will need to have access to the ngmix flat output files in order to use the MOF results. These should be installed to the following location under `DESDATA`

```
${DESDATA}/EXTRA/meds/{meds version}/mof-data/{run}/{coadd run}/{coadd tile}-{meds version}-mof-{run}.fits
```

These files contain two important FITS extensions. The first extension, called 'model_fits', contains the 
output model parameters for each object along with a series of flags and other bits of ngmix metadata computed 
for each object. The second extension, called 'nbrs_data', contains the Jacobian and PSF model parameters for the nbrs for each epoch for each band for each object. This data is needed to actually render the models in the 'model_fits' extension.

Note that coadd images (i.e., `cutout_index=0` in MEDS) cannot have the nbrs subtracted. I suggest you subtract the nbrs from each epoch and then make a new coadd image around the object. You could even use the MEDS stamps to do this.

## Building New MEDS Files with Nbrs Subtracted
A script, `ngmixer-meds-mof-nbrs-correct` has been provided to build a clone of a given MEDS file, but with all of the nbr images subtracted from the file. See the help menu of the script for instructions on running it. The new MEDS file is installed as a new MEDS release with `-mof-{run}` appended to the name. For example, `DES0347-5540-r-meds-tb-y1a1-v01c.fits.fz` becomes `DES0347-5540-r-meds-tb-y1a1-v01c-mof-{run}.fits.fz` where `{run}` is the ngmix run (e.g., `y1-018`). This file is in the `$DESDATA/meds/tb-y1a1-v01c-mof-{run}` MEDS release directory.

## Subtracting Nbrs On-the-fly in Python
A set of utilities has been written to allow external codes to interface into the MOF nbrs rendering routines in order to subtract nbrs on-the-fly. These utilities are in python (sorry anyone who does not use python!). The docstrings of the routines contain a guide on how to do this. The routines can be imported via `ngmixer.RenderNGmixNbrs` or for the DES-specific one which has a simpler interface, `ngmixer.DESRenderNGmixNbrs`. Both routines require access to the ngmix flat files, which should be located under DESDATA above. Generally, the `RenderNGmixNbrs` class has a more advanced interface.

One detail when doing this is that you may need to (if using `RenderNGmixNbrs`) extract an appropriate segmap for your object. The code internally uses the following statement to extract the segmap from the MEDS files
```python
try:
    seg = mfile.interpolate_coadd_seg(mindex, cutout_index)
except:
    seg = mfile.get_cutout(mindex, cutout_index, type='seg')
```
Here `mfile` is the MEDS file opened via `meds.MEDS('path/to/file')`, `mindex` is the index of the object in the MEDS file, `cutout_index` is the index of the desired cutout in the MEDS file. 

If you use the `DESRenderNGmixNbrs` class, you will not need to worry about getting the segmap yourself.

## Subtracting Nbrs On-the-fly from the Command Line
At the cost of extra I/O, one can make nbrs subtracted MEDS files for just a subset of objects using the `ngmixer-meds-mof-nbrs-correct` script. This enables processing scripts like this
```bash
#!/bin/bash

# extract a nbr subtracted chunk to disk
ngmixer-meds-mof-nbrs-correct {mof outputs} \
                              {MEDS file} \
                              --object-range=10,13 \
                              --output-file=test.fits.fz \

# dummy command
my_process_meds_chunk test.fits.fz > outputs.dat

# clean
rm test.fits.fz
```
Here `--object-range` is a zero-indexed, inclusive range of objects to extract from the MEDS file (i.e., objects at index 10, 11, 12, and 13 in the MEDS file for this example). It is important to specify `--output-file` to point to a local temp file, otherwise the extracted MEDS file gets written into DESDATA. (In fact, `ngmixer-meds-mof-nbrs-correct` will complain if you try to do this.)

## Using `ngmixer` to Subtract Nbrs for other `ngmixer` Runs
Finally, you can feed MOF outputs from one run of `ngmixer` into another run (i.e., a run for metacal) and have 
the code subtract the nbrs on-the-fly. Once a MOF run has been installed under DESDATA, this is very straight forward. You simply add the following key to the `run config` file

```yaml
mof_version: 'y1-018' # run value from the MOF run
```

This key will tell the code to feed the MOF output file back into ngmix via the `--mof-file` option to the `ngmixit` command. 