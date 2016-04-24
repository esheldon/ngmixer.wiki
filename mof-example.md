# Multi-object Fitting with `ngmixer`
The multi-object fitting (MOF) routines in `ngmixer` use an iterative method to simultaneously fit light profiles to all objects in a given MEDS file. Roughly, the MOF routines have two main steps. 

1. All of the objects in a given MEDS file are decomposed into groups called FoFs (friends-of-friends). The idea is that any object within a FoF is possibly impacted (i.e., the light profiles overlap) by another object in the FoF but no objects outside the FoF. Currently, the FoFs are built by computing the overlap of the stamps used to make the MEDS file with a buffer. This procedure assumes that the stamps in the MEDS files are sized such that they contain the vast majority of the light associated with the object.

2. Every object in each FoF is fit with an iterative method. A fiducial fit is performed for each object, fitting the objects in the largest stamps first. Then an object is selected at random, all of the other objects that impact this object are subtracted from the stamps using their  model fits (These are the neighbors of this object.), and the object is refit. This procedure is repeated until convergence. The parameters from each fit of each object are used right away to render the neighbors of the next object. (This procedure is similar to over-relaxation used in relaxation techniques for Poisson solvers.) It is not clear this trick improves the code convergence a ton. 

The convergence criterion are a compromise between practical limits on the runtime of the code and perfect convergence. Motivated largely by experience, the number of iterations in step 2 above is limited to 15, no FoF can converge before 10 iterations, and a FoF is declared converged if the maximum difference between the parameters between two iterations is at most half the reported error bar on the parameter. In practice, many FoFs converge to better than ~0.1 the reported error bar by 10 iterations. FoFs with very high signal-to-noise objects (where the simple models from `ngmix` don't match the data well), or FoFs with bright stars where the PSF models tend to not be correct, tend to converge the worst. Early tests in simulations showed that this scheme worked well enough while not wasting too much CPU time.

## A MOF Example
As of April 2016, a good place to look for an example of how to run the MOF below is here at SLAC
```
/nfs/slac/des/fs1/g/sims/beckermr/DES/y1_ngmix/tb_y1a1_v01c/work017
```
In particular, there is a script here that submits jobs at SLAC to make nbrs-corrected MEDS files, `corr_tiles.sh`.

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
concat_type: 'concat-des'     # specifies how to collate the results and build 
                              #  DES output fields
```

The `run config` file is named `run-{run}.yaml`. Put this in the same venv as above. By default, if you set the `run` field in the `run config` to `y1-018` the code expects an `ngmix config` called `ngmix-y1-014.yaml`. You can set this by hand by setting the `ngmix_config` field in the `run config`.

##### Build the `ngmix config`
The `ngmix config` controls how `ngmix` itself runs. Much of the options in this file are passed through into `ngmix` itself and subject to change. 

An `ngmix config` looks like

```yaml
# MOF with cmodel fits

# the following two options specify which classes in ngmixer to 
#  use to fit the objects and to read the data. these parameters 
#  correspond directly to classes
fitter_type: "max-ngmix-boot" # which fitter to use, see 
                              #  ngmixer/__init__.py
imageio_type: "meds-des-y1"   # which imageio class to use to 
                              #  read data, see ngmixer/imageio/__init__.py

# basic fitting options
fit_me_galaxy: True           # fit the objects using a full likelihood 
                              #  over all epochs
fit_coadd_galaxy: False       # just fit the coadd image (BAD! DO NOT USE!)

# some i/o parameters
read_wcs: True                # read the coadd WCS (needed for the ME MOF)
read_me_wcs: False            # read the ME WCS (not currently used)
prop_sat_starpix: True        # propagate any saturated pixels in any band 
                              #  all bands - need to make the MOF stable
flag_y1_stellarhalo_masked: True # flag objects in DESDM-marked stellar halos
                                 #  needed to make MOF stable for DES Y1
intr_prof_var_fac: 0.0        # always set to zero

# MOF options
model_nbrs: True              # turn on the MOF routines
model_nbrs_method: 'subtract' # which way to remove the nbrs (always `subtract`)

# this block controls MOF convergence
mof:
    # a FoF is converged if the max difference between the current params and previous 
    #  iteration measured by the absolute difference, or fractional difference, or 
    #  difference over the reported error is less than the following fields
    # the order of parameters is [row,col,g1,g2,T,band0,band1,band2,band3]
    # the number bands must match the number of bands in the run config
    # these criterion are computed over all object in the FoF except
    #  objects in the FoF which have a failed in fit in the current or previous 
    #  iteration
    maxabs_conv:  [1.0e-3,1.0e-3,1.0e-6,1.0e-6,1.0e-6,1.0e-6,1.0e-6,1.0e-6,1.0e-6]
    maxfrac_conv: [1.0e-6,1.0e-6,1.0e-6,1.0e-6,1.0e-6,1.0e-3,1.0e-3,1.0e-3,1.0e-3]
    maxerr_conv: 0.5 
    max_itr: 15     # max number of iterations
    min_itr: 10     # min number of iterations, code will not stop on FoF before this
    min_useg_itr: 1 # for the first {min_useg_itr{ iterations, the code will use 
                    #  uberseg weight maps - always make this at least 1, otherwise 
                    #  code will not covnerge well
    write_convergence_data: False # for debug work, writes a ton of data, keep off
    convergence_model: 'cm'       # which model to use for convergence debug

# parameters for ngmix fitting
# generally, do not adjust these
max_pars:
    method: 'lm' 
    ntry: 2

    use_fracdev_grid: False
    fracdev_range: [0.0,1.0]
    TdByTe_range: [0.0,1.0e+12]
    
    lm_pars:
        maxfev: 2000
        xtol: 5.0e-5
        ftol: 5.0e-5

# max box size in MEDS to fit, comment out for MOF
#max_box_size: 48

# which weight map to use, always set to 'mof'
# see the method `_get_meds_weight` in ngmixer/imageio/medsio.py
region: 'mof'

# minimum weight value, everything below this value is set to zero
min_weight: 1.0e-4

# IGNORE THE FLAGGING BLOCK, this needs work, talk to Erin Sheldon
# flagging
#replacement_flags: "${DESDATA}/EXTRA/combined-image-flags/sva1_astrom_run1.0.1_stats_flagged_sheldon_psfv3_blacklists.json"

# astrom
# 2**0 + 2**1 + 2**2 + 2**3 + 2**5 + 2**6 + 2**7 + 2**8 + 2**9
#  = 1007
# blacklists
# 2**(10+0) + 2**(10+1) + 2**(10+2) + 2**(10+3) + 2**(10+4) = (31<<10)
#  = 31744
# psf
# 2**(15+0) + 2**(15+1) + 2**(15+4)
#  = (19<<15)
# total
# 
# 1007 + (31<<10) + (19<<15)
#  = 655343
image_flags2check: 655343
# END OF FLAGGING BLOCK

# PSF options, DO NOT USE THE PSF RERUN FOR MOF YET
use_psf_rerun: False
psf_rerun_version: "v8"

# there are subtle differences in how DESDM and ngmix normalizes the PSF models
# talk to Eli Rykoff about this
# basically, PSFex sets the integral of the PSF model such that a PSF flux measured 
#  with the model matches some reference mag. this is done as part of the PSF fit. in 
#  DES, the reference mag is a simple aperture mag (6 arcsec I think?). 
# ngmix uses a normalization of unity by default
# in order to match the ngmix PSF mags to the DESDM ones, you have to direct the 
#   code not to normalize the PSF to unity.
# so the following option does this via
#  True: normalize the PSF model to unity when doing the PSF mags
#  False: use the input PSFex normalization for PSF mags
# thus always keep this option set to False
normalize_psf: False

# turn on printing pars, nice for debug work
print_params: True

# how to fit the PSF
# do not change these
# three Gaussians below
psf_pars:
    model: 'em3'
    ntry: 20
    maxiter: 5000
    tol: 5.0e-6

# recompute the cov matrix of params using a Hessian from numerical derivatives
# do not change this
# recomputed cov matrices make the code not covnerge well at all!
replace_cov: False
cov_pars:
    m: 5
    h: 1.0e-3

# how to compute the SV 'round' pars for object selection
# do not change this
round_pars:
    fitter_type: 'max'

# old block for importance sample shears with lensfit
# ignore by the code
# here for keeping records
isample_pars:
    nsample: [500,500]
    ifactor: 1.0
    df: 2.1

    # assuming 3 bands and asinh parameters
    min_err: [1.0e-4,1.0e-4,
              1.0e-3,1.0e-3,
              1.0e-4,
              1.0e-4,1.0e-4,1.0e-4]
    max_err: [1.0,1.0,
              2.0,2.0,
              1.0,
              1.0,1.0,1.0]

    asinh_pars: [4,5,6,7]


# use log(T), log(bandXXX) as pars
# do not use this
use_logpars: False

# which model to fit
# always use cm for cmodel
# do not adjust!
model_pars:
    cm:
        # prior for the shears
        g:
            type: "cosmos-sersic"

        # priors for the area T
        T:
            type: "TwoSidedErf"
            pars: [-10.0, 0.03, 1.0e+06, 1.0e+05]

        # priors for the counts
        counts:
            type: "TwoSidedErf"
            pars: [-1.0e+04, 1.0, 1.0e+09, 0.25e+08]
            repeat: True

        # priors for the center
        cen:
            type: "dgauss"
            width: 0.27

        # priors for fracdev
        # for now use stuff from great-des
        # see file below
        fracdev:
            file: '/nfs/slac/des/fs1/g/sims/beckermr/DES/y1_ngmix/tb_y1a1_v01c/work003/sfit-noisefree-c01-fracdev.fits'

# for lensfit, whether or not to do the lensfit shear comps
# ignored right now
do_shear: False

# checkpoint times in minutes, needed in case we pass a batch system
#  limit
# 0 means after the first object
checkpoints: [0,5,10,15,20,25,
              30,60,
              90,120, 
              150,180,
              210,240,
              270,300,
              330,360,
              390,420,
              480,540,
              600,700,
              800,900,1000,1200,1400,1600,1800,2000]
```

The `ngmix config` should be in a file named `ngmix-{run}.yaml` where the `{run}` is the same as in the `run config`. 

### Setup Extra Scripts and Tile List
Next, you need to make a tile list and it is helpful to setup a few extra scripts. 

* Put the list of tiles in a given MEDS release you want to run in a file called `tiles.txt` in the venv. 

* Further, in a file called `extra_cmds.txt`, you need to put commands to source the venv you are using 
for bash. This looks like
```bash
source /path/to/your/venv/bin/activate
```
Commands in this file get executed by the job scripts before each chunk is run. 

* The following script is hugely helpful in terms launching runs with the `megamixit` script (see below). 
```bash
#!/bin/bash
seed=      # put your seed here
megamixit \
    --clobber \
    --system=slac-array \
    --queue=medium \
    --extra-cmds=extra_cmds.txt \
    --seed=${seed} \
    --noblind  \
    ${1} \
    run-{run}.yaml \
    tiles.txt
```
See the `megamixit` command for what these options do. Put this script in a file called `megamix.sh` in the 
venv above.

* NOTE: NEVER BLIND THE MOF OUTPUTS! THIS WILL MESS UP THE SUBTRACTION OF THE NBRS LATER. 
Thus always keep the `--noblind` option on. The blinding in `ngmixer` right now is just 
that from SV. This will need to be changed to be done for Y1. 

* Always specify a unique seed for each MOF run. The seed given above will be used to set seeds for each chunk of the MOF run. Thus every run of the code is exactly reproducible. 

### Running the Code
As described above, the code is run in two broad steps. Each of these steps is complete by executing a series of commands with the `megamixit` script. 

##### Building the Nbrs Files
The files describing the FoFs only need to be built once per MEDS file. So in many cases, these files will 
already exist and this step can be skipped. 

To build the nbrs files (after activating the venv):

1. execute `./megamix.sh setup-nbrs`
2. execute `./megamix.sh run-nbrs`

These two commands will setup the jobs for the nbrs and submit them to the queue at SLAC. 
The runtime for these jobs varies from ~5 to ~30 minutes and one is submitted per tile. 

##### Run the MOF Code
Once the nbrs files describing the FoFs are built, the actual MOF code can be run. 

To run the MOF code, do the following (after activating the venv)

1. execute `./megamix.sh setup` - this will setup the jobs for each tile in the tile list `tiles.txt`
2. execute `./meagmix.sh run` - this submits the jobs to the queue at SLAC

Some jobs will take too long to complete in the medium queue. These jobs have really big FoFs in them. 
The code checkpoints automatically. Thus once all jobs submitted after typing `./megamix.sh run` have 
completed, you can type `./megamix.sh run` again and the code will only resubmit jobs that have not 
completed. You can change the queue option in the `megamix.sh` script above to `long` to run the 
really big FoFs. 

As the code completes, you should verify the outputs. Run `./megamix.sh verify` to have the code 
check all of the outputs. This will take a while, so have this script put its output into a file 
and then grep the file for "error". If you get nothing, things are good. Otherwise, investigate the 
failures!

Once all of the jobs have completed, you need to collate and link the outputs. The collate step 
gathers the results from each chunk and puts them into a flat file per tile. The link step makes 
symlinks to all of the flat files in a nice spot. To do this, type `./megamix.sh collate-link`. 

Finally, once this last step is done, you can install the outputs so that other people can use them. 
This can be done via `./megamix.sh install-mof`. This command writes the MOF outputs into DESDATA for 
use later. They are stored at 
```
${DESDATA}/EXTRA/meds/{meds version}/mof-data/{run}/{coadd run}/{coadd tile}-{meds version}-mof-{run}.fits
```
