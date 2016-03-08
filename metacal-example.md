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

```


## Build `ngmix` Config

