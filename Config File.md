> [!NOTE]
> The configuration file should describe what settings were used for a specific model run.
> It's cleaner to hard-code parameters and URLs and such if they are not actually mutable.
> These should still be recorded along with the model run for reporting purposes, committed to metadata tables.

# Config File

```yaml
# Config for graphs and tables being produced
reporting:
  scenario_name: Naturalistic Futuristic Framework No. 1
  # Should the datetime be included in output? Not relevant for publication, but very handy
  # when you're experimenting
  include_datetime: true
  authors:
    - Thing One
    - Thing Two

# Define the classes in use in the model
lulc_classes:
  # key "forest": internal name
  forest:
    # pretty name for reporting
    pretty_name: Forest
    # aggregation: comma separated list of underlying classes. if the LULC data source
    # does not require aggregation, this parameter can be left off.
    # an idiomatic yaml list would make the file illegible, so i'd rather add a parsing
    # step here
    aggregation: 1, 2, 3, 4
  arable:
    pretty_name: Arable Land
    aggregation: 4, 6
  water:
    pretty_name: Lakes and Rivers
    aggregation: 8, 9
  # questionable: do we need an "other" class if this is conceptually very close to
  # setting the class to NA / NULL? essentially, we're saying "we know there is a class
  # here, so it's not nothing, but we also cannot apply useful transitions to it in the
  # future"
  other:
    pretty_name: Other Classes
    aggregation: 12, 13, 14, 49

transitions:
  # Inclusion criterion: for now a certain fraction of the surface area needs to change
  # in order for the transition to be modelled
  inclusion_threshold: 0.005
  # disallowed transitions: where logic forbids transitions
  disallowed:
    water: other # water to other
    other: forest # other to forest, see comment if an explicit "other" class is a good concept

interventions:
  protected_areas: # name is tied to logic that reads these parameters
    pretty_name: Nature protection areas
    masks:
      - $cachedir/protected_areas.gpkg
  glaciers:
    pretty_name: Deglaciation
    masks:
      # An intervention may read from a set of files.
      # The temporal evolution expressed here could also be (more reliably) be expressed
      # in a netcdf/hdf
      - $cachedir/glacier_extent_2020.tif
      - $cachedir/glacier_extent_2030.tif
      - $cachedir/glacier_extent_2040.tif
  forest_expansion:
    # An intervention may also just use existing predictor data
    pretty_name: Ecohydrological Covariates
```

# Host Specific Settings

These would likely be nice to implement as R options.

```sh
EVOLAND_CACHE_DIR=$HOME/evoland-cache
```
