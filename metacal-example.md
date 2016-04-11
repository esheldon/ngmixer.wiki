# Steps to Run a Release

## Where Do the Outputs Go?!

See `megamixer.py` there is logic to deal with this. In order of preference

* `NGMIXER_OUTPUT_DIR` environment variable
* `output_dir` in the run config (below)
* `cwd`


## Build Run Config

### Decide where the run config will be

* Set the `NGMIXER_CONFIG_DIR` and refer
to it by run name when calling `megamixit`.  location is `NGMIXER_CONFIG_DIR/run_config/run-${run}.yaml`
* You can have file anywhere and send that whole path to `megamixit`. But don't set `NGMIXER_CONFIG_DIR`

### Create a config file

Note the `run` field matches the name of the file.

Here is a full worked example
```yaml
# run name
run: 'y1-014' # put your run name here (i.e., 'y1-mcal-001')

# versions
meds_version: 'tb-y1a1-v01d'
nbrs_version: '001'
obj_flags_version: '001'
mof_run: 'y1-018' # optional key to indicate that fits from 
                  # MOF run y1-018 should be used to subtract nbrs
                  # needs file under to exist and be from a MOF run 
                  # DESDATA/EXTRA/meds/{meds_version}/mof_data/{mof_run}
                  #   /{coadd_run}/{coadd_tile}-meds-{meds_version}-mof-{mof_version}.fits

# job setup
num_fofs_per_chunk: 100
output_dir: '.'

# what to do
bands: ['g','r','i','z']

# how to assemble results
concat_type: 'concat-des'
```


## Build `ngmix` Config

* Set the `NGMIXER_CONFIG_DIR`. Then the name depends on the run above.  location is `NGMIXER_CONFIG_DIR/ngmix_config/ngmix-${run}.yaml`
* There can be a `ngmix_config` entry in the run config, pointing to the file.
* lastly looks for `ngmix-${run}.yaml` in the CWD

An example `ngmix` config:
```yaml
# MEDS reading
imageio_type: "meds-des-y1" # which MEDS reader you want to use

# should you read the WCS out of the image headers
read_wcs: False
read_me_wcs: False

# extra Y1 options

# propagate 'saturated' pixels near stars (see the code)
#  from any band to all bands (using 'compositing' from MEDS)
#  the new mask is expanded by XYZ pixels on the edge 
prop_sat_starpix: False

# ignore any object whose center is in a region that 
#  DESDM marks as being in a stellar halo
flag_y1_stellarhalo_masked: False

# image fitting
fitter_type: "metacal-ngmix-boot"

# use the modeled nbrs to subtract them from the stamp?
model_nbrs: True
model_nbrs_method: 'subtract' # always 'subtract'

# old gmix_meds options
fit_me_galaxy: True
fit_coadd_galaxy: False

# ML fit parameters
max_pars:
    method: 'lm'
    ntry: 2    
    lm_pars:
        maxfev: 2000
        xtol: 5.0e-5
        ftol: 5.0e-5

# fit stamps only below some maximum size
#max_box_size: 48

#region: "cweight-nearest" # uberseg
region: 'weight' # use the raw weight maps w/ MOF?

# clip weights below this to zero
min_weight: 1.0e-4

# flagging FIXME!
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

# PSF reruns?
use_psf_rerun: False
psf_rerun_version: "v8"

# do you normalize the PSF integral to unity when computing PSF mags?
normalize_psf: False

# be more verbose
print_params: True

psf_pars:
    model: 'em3'
    ntry: 20
    maxiter: 5000
    tol: 5.0e-6

replace_cov: False
cov_pars:
    m: 5
    h: 1.0e-3

round_pars:
    fitter_type: 'max'

use_logpars: False
model_pars:
    gauss:
        g:
            type: "cosmos-sersic"

        # for asinh pars
        T:
            type: "TwoSidedErf"
            pars: [-10.0, 0.03, 1.0e+06, 1.0e+05]
            #type: "lognormal"
            #mean: 1.26
            #sigma: 4.75

        counts:
            type: "TwoSidedErf"
            pars: [-1.0e+04, 1.0, 1.0e+09, 0.25e+08]
            repeat: True

        cen:
            type: "dgauss"
            width: 0.27

do_shear: False

# checkpoint times in minutes, needed for condor in case we pass a batch system
# limit such as in the condor scavenge.
# 0 means after the first object

# checkpoints in minutes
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

## Run the `megamixer`

This script is useful
```bash
#!/bin/bash

seed=<put your seed here>
megamixit \
    --clobber \
    --system=slac \
    --queue=medium \
    --extra-cmds=extra_cmds.txt \
    --seed=${seed} \
    ${1} \
    y1-mcal-001 \
    y1a1
```

The commands are 
```bash

./megamix.sh setup # write all scripts and config files
./megamix.sh run   # submit/run jobs if megamixer can
./megamix.sh collate # collate outputs into single tile outputs
./megamix.sh link  # build symlinks to {run}/output

# optional cmds
./megamix.sh archive # archive the run
```
