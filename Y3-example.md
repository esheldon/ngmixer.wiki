# Full example for Y3

These instructions are now for the MEDS files made by Erin Sheldon,
not those made by DESDM

## Getting MEDS and PSF files for a Tile

Example config files for processing MEDS files are in the
[ngmix-y3-config](https://github.com/esheldon/ngmix-y3-config) repo:  First
git clone that repo.  Let's assume for what follows that
you clone it to ~/git/ngmix-y3-config

Define the environment variable `$MEDS_DIR`. This is where the MEDS files and will be copied.
Also, define the `$TMPDIR` variable to point to a directory for temporary files.
This would preferably be a local disk.

Make sure you have a ~/.netrc with the following type of entry
```
machine www.cosmo.bnl.gov login {login} password {password}
```
and make sure it has the right permissions
```
chmod 700 ~/.netrc
```

Now run the `ngmixer-prep-tile` code
```
ngmixer-prep-tile y3v02 DES0310-2124
```
Files appear here
```
$MEDS_DIR/y3v02/DES0310-2124
```
You can limit the bands that are downloaded.  For example to just get
riz you can use
```
ngmixer-prep-tile --bands=riz y3v02 DES0310-2124
```

## Configuration Files for Running `ngmixit`

The basic code is called `ngmixit`, and one of the inputs is a configuration
file. Example config files are at
[ngmix-y3-config](https://github.com/esheldon/ngmix-y3-config).
You have already cloned this repo at this point.

An example config file to run just ngmix (no MOF or metacalibration) is
[run-ngmix-cm-001.yaml](https://github.com/esheldon/ngmix-y3-config/blob/master/run-ngmix-cm-001.yaml).
This is good for testing because it has the least setup and no need for galsim.

An example MOF file
[run-mof-001.yaml](https://github.com/esheldon/ngmix-y3-config/blob/master/run-y3a1-main-mof-001.yaml)

## Processing coadd tile(s) in chunks

The code to process the MEDS files is called `ngmixit` but you don't need to
know how to run it directly.  We use the `megamix-meds` code to set up
processing for a tile or set of tiles, including writing out
shell scripts to run the `ngmixit` code.  The processing is done in chunks.

Define the environment variable `NGMIXER_OUTPUT_DIR`.  This is where the
output files go, as well as the scripts used to run `ngmixer` and the
submission scripts for your batch system.

Make a file that holds the tile list you which to process.  Here we will just
process this one tile.  The format is YAML.  Let's call it `test-tiles.yaml`.
```yaml
medsconf: "y3v02"

tile_ids: [
    DES0310-2124,
]
```
Now we run the `megamix-meds` script.  It is useful to make a wrapper shell
script.  Lets call it `megamix-test-tiles.sh`
```bash
#   Possible commands are:
#        setup - setup jobs
#        setup-nbrs - setup jobs for neighbors/fof finding
#        collate - combine job outputs into a single file
#        verify - verify that all job outputs are present and OK
#        clean - clean all outputs from a run
#        archive - run after collate to delete intermediate files and tar logs

if [[ $# -lt 1 ]]; then
    echo "usage: $(basename $0) cmd"
    exit 1
fi

cmd=$1

if [[ $cmd == "setup-missing" ]]; then
    cmd="setup"
    extra="--missing"
    echo "setup for missing"
else
    extra=""
fi

# you could make your own config and use that here
config="$HOME/git/ngmix-y3-config/run-ngmix-cm-001.yaml"
tiles="test-tiles.yaml"

megamix-meds                       \
    --system=slac                  \
    --skip-errors                  \
    --noblind                      \
    $config                        \
    $cmd                           \
    $tiles
```
Note `--noblind` since we don't blind these outputs.  Also note we are creating
batch submission scripts for the LSF system at slac; if you leave that off
only the bash scripts will be made.

As noted, there are a few command types.  For the simple ngmix or metacal run we only
use `setup` and `collate` generally.
```bash
# create the scripts to run each chunk of each tile, as
# well as the LSF submission scripts
bash megamix-test-tiles.sh setup
```
The chunking of the MEDS file is defined in the config file in the "jobs:"
section.  We are doing 500 objects per chunk.  The files written are as
following
```
$NGMIXER_OUTPUT_DIR/ngmix-cm-001/DES0310-2124/chunk007000-007499/DES0310-2124-ngmix-cm-001-007000-007499.sh
$NGMIXER_OUTPUT_DIR/ngmix-cm-001/DES0310-2124/chunk017500-017999/DES0310-2124-ngmix-cm-001-007000-007499.lsf
```
The `.sh` file is the shell script you can run. It also wrote a batch
submission script for the lsf system.  Output files also go there.  After
running all the chunks one can collate them into a single file
```bash
bash megamix-test-tiles.sh collate
```
The collated file appears at
```bash
$NGMIXER_OUTPUT_DIR/ngmix-cm-001/output/
```

You can compare the output file (or a chunk) to an existing output file
here

http://www.cosmo.bnl.gov/Private/gpfs/workarea/desdata/wlpipe/y3v02-cm-001/output/DES0310-2124-y3v02-cm-001.fits

If you have only one of the chunks, you can match by the `id` column

## running MOF

MOF requires some additional setup.  First the friends-of-friends (FOF) groups
must be defined.  Lets use the MOF example `run-mof-001.yaml` for the
config.  You should make a new megamix.sh type script that uses this config.
Lets call it `megamix-test-tiles-mof.sh`
```bash
if [[ $# -lt 1 ]]; then
    echo "usage: $(basename $0) cmd"
    exit 1
fi

cmd=$1

if [[ $cmd == "setup-missing" ]]; then
    cmd="setup"
    extra="--missing"
    echo "setup for missing"
else
    extra=""
fi

config="$HOME/git/ngmix-y3-config/run-mof-001.yaml"
tiles="test-tiles.yaml"

megamix-meds                       \
    --system=slac                  \
    --skip-errors                  \
    --noblind                      \
    $config                          \
    $cmd                           \
    $tiles
```

```bash
# setup neighbors FOF scripts
bash megamix-test-tiles.sh setup-nbrs
```
These scripts appear as so
```bash
$NGMIXER_OUTPUT_DIR/run-mof-001/DES0310-2124/DES0310-2124-mof-001-nbrslist.sh
$NGMIXER_OUTPUT_DIR/run-mof-001/DES0310-2124/DES0310-2124-mof-001-nbrslist.lsf
```
Run all those scripts (or submit to a batch system). Then create the chunk
processing scripts.
```bash
# setup neighbors FOF scripts
bash megamix-test-tiles-mof.sh setup
```
This creates the same sort of scripts we created for the metacal run.  One can then
collate the chunks as normal
```bash
# setup neighbors FOF scripts
bash megamix-test-tiles-mof.sh collate
```


# old docs for desdm MEDS files

## Getting MEDS and PSF files for a Tile

The tile list and example config files are in the [ngmix-y3-config](https://github.com/esheldon/ngmix-y3-config)
repo:  The tile list is  [y3a1tiles.csv](https://github.com/esheldon/ngmix-y3-config/blob/master/y3a1tiles.csv) and the PSF list is [y3psfs.csv](https://github.com/esheldon/ngmix-y3-config/blob/master/y3psfs.csv).  You need to git clone that repo and use those csv files below.  

Define the environment variable `$MEDS_DIR`. This is where the MEDS files and will be copied.

Make sure you have a ~/.netrc with the following type of entry
```
machine desar2.cosmology.illinois.edu login {your_login} password {your_password}
```
and make sure it has the right permissions
```
chmod 700 ~/.netrc
```

Now run the `ngmixer-prep-tile` code, which was mostly written by Brian Yanny
```
ngmixer-prep-tile DES0241-3457 y3a1tiles.csv y3psfs.csv
```
Files appear here
```
$MEDS_DIR/Y3A1/DES0241-3457_r2674p01/
```
Note the full tile identifier used in the path is `DES0241-3457_r2674p01` not just `DES0241-3457`.  You can send either as an argument for the `ngmixer-prep-tile` code.


