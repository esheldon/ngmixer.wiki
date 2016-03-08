# Steps to Run a Release

## Where Do the Outputs Go?!

See `megamixer.py` there is logic to deal with this. In order of preference

* `NGMIX_OUTPUT_DIR` environment variable
* `output_dir` in the run config (below)
* `cwd`


## Build Run Config

### Decide where the run config will be

* Set the `NGMIX_CONFIG_DIR` and refer
to it by run name when calling `megamixit`.  location is `NGMIX_CONFIG_DIR/run_config/run-${run}.yaml`
* You can have file anywhere and send that whole path to `megamixit`. But don't set `NGMIX_CONFIG_DIR`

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

# job setup
num_fofs_per_chunk: 100
output_dir: '.'

# what to do
bands: ['g','r','i','z']

# how to assemble results
concat_type: 'concat-des'
```


## Build `ngmix` Config

* Set the `NGMIX_CONFIG_DIR`. Then the name depends on the run above.  location is `NGMIX_CONFIG_DIR/ngmix_config/ngmix-${run}.yaml`
* There can be a `ngmix_config` entry in the run config, pointing to the file.
* lastly looks for `ngmix-${run}.yaml` in the CWD