# Multi-object Fitting with `ngmixer`
The multi-object fitting (MOF) routines in `ngmixer` use an iterative method to simultaneously fit light profiles to all objects in a given MEDS file. Roughly, the MOF routines have two main steps. 

1. All of the objects in a given MEDS file are decomposed into groups called FoFs (friends-of-friends). The idea is that any object within a FoF is possibly impacted (i.e., the light profiles overlap) by another object in the FoF but no objects outside the FoF. Currently, the FoFs are built by computing the overlap of the stamps used to make the MEDS file with a buffer. This procedure assumes that the stamps in the MEDS files are sized such that they contain the vast majority of the light associated with the object.

2. Every object in each FoF is fit with an iterative method. A fiducial fit is performed for each object, fitting the objects in the largest stamps first. Then an object is selected at random, all of the other objects that impact this object are subtracted from the stamps using their  model fits (These are the neighbors of this object.), and the object is refit. This procedure is repeated until convergence. The parameters from each fit of each object are used right away to render the neighbors of the next object. (This procedure is similar to over-relaxation used in relaxation techniques for Poisson solvers.) It is not clear this trick improves the code convergence a ton. 

The convergence criterion are a compromise between practical limits on the runtime of the code and perfect convergence. Motivated largely by experience, the number of iterations in step 2 above is limited to 15, no FoF can converge before 10 iterations, and a FoF is declared converged if the maximum difference between the parameters between two iterations is at most half the reported error bar on the parameter. In practice, many FoFs converge to better than ~0.1 the reported error bar by 10 iterations. FoFs with very high signal-to-noise objects (where the simple models from `ngmix` don't match the data well), or FoFs with bright stars where the PSF models tend to not be correct, tend to converge the worst. Early tests in simulations showed that this scheme worked well enough while not wasting too much CPU time.

## Running the MOF
This section contains practical advice on running the MOF. The instructions are specific to SLAC, but the steps can be generalized. 

### Setup the Code
Find a location that has enough disk space to store the data. You will need ~1 GB per coadd tile. In this location, my recommendation is to make a virtual environment. In it, install both `ngmix` and `ngmixer`. By doing this, you have an exact copy of the main codes used for the run. 

### Setup the Parameter Files
A MOF run requires three parameter files, a `nbrs config`, a `run config` and an `ngmix config` plus a list of tiles to be run. There are several ways to setup the code and parameter files. I will take here the convention that the parameters files are copied into the same directory as the virtual environment (venv) made above. (Erin Sheldon prefers to store them globally using environment variables. If you want to go this route, see the [[metacal example]] or ask him directly.)

All parameters files should be committed to a repo. For DES Y1, we are using this repo https://github.com/esheldon/ngmix-y1-config. 

##### Building the `nbrs config`
The `nbrs config` controls how the FoFs are built from the MEDS files and stamps. A `nbrs config` looks like

```yaml
#config file for nbrs list
nbrs_version: '001'         # the version, only 001 was ever made

nbrs_pars:
    buff_type: 'tot'        # controls how buffer is built, see docstring 
                            #  of MedsNbrs in ngmixer/nbrsfofs.py
    buff_frac: 0.25         # fraction by which to increase the buffer
    maxsize_to_replace: 256 # replace stamps with this size by new_maxsize
    new_maxsize: 384        # new maxsize for maxsize_to_replace
    check_seg: True         # any object in the coadd seg is a nbr too
```

The `nbrs config` file is named `nbrs-{nbrs_version}.yaml`. 

##### Build the `run config`
The `run config` controls how a given set of config files (specifying what to be done) is run over the data. (Note that the `run config` version below is tied to the `ngmix config` version, since some parameters in the `run config` control data processing steps. This is not ideal, but necessary due to the structure of the processing steps.)

A `run config` looks like

```yaml
run: 'y1-018'                 # run name for whole ngmix run

# versions
meds_version: 'tb-y1a1-v01c'  # which MEDS files to use
nbrs_version: '001'           # which nbrs config to use
obj_flags_version: '001'      # NOT USED, but leave in place

# how to run the code
num_fofs_per_chunk: 100       # run tiles in chunks of 100 FoFs per tile
output_dir: '.'               # put outputs in the cwd (if you use the venv 
                              #  above, this will put the outputs right in the 
                              # venv directory

# what to do
bands: ['g','r','i','z']      # which bands to run (always griz!)

# how to assemble results     
concat_type: 'concat-des'     # specifies how to collate the results and build DES
                              #  output fields
```