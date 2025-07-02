# Overview

The database is intended to be a reasonably small [DuckDB](https://duckdb.org/) file that includes the following information:

- `conf`: Configuration & Parametrization (struct/json)
- `ref_coords`: Landscape tessellation (base grid, polygons, centroids)
- `periods`: Time periods metadata
- `lulc_data` + `lulc_meta`: LULC data and metadata
- `pred_data` + `pred_meta`: Predictor data and metadata
- `trans_meta`: Transition metadata, indicating the viability of modelling them from a statistical or conceptual point
- `trans_preds`: Transitions and their associations to predictors (m to n relation)
- `intrv_data` + `intrv_meta`: Interventions (masks, values) with their parameters (struct/json)
    - Examples: Forced assignment of deglaciating areas, reduced likelihood of transition in protected areas
- `trans_models`: Storing model metadata and model objects.
- `alloc_params`: Storing the allocation parametrization

# Tables

## `conf`

| pk  | colname | type   | description                                                       |
| --- | ------- | ------ | ----------------------------------------------------------------- |
| *   | name    | str    | Either 'default' or a scenario name                               |
|     | config  | struct | A [DuckDB struct][structdocs] or JSON of configuration parameters |

[structdocs]: https://duckdb.org/docs/stable/sql/data_types/struct

This table is imported from a YAML or JSON config file.
To ensure that model parameters and data are kept in a compatible state, configuration/parameters should be read from this table.
When the config is changed and imported again, this setup _can_ be used to avoid footguns like incompatible parametrizations, e.g. checking that a given data source has indeed been imported from the same exact URL indicated in the config file.

## `ref_coords`

| pk  | colname      | type              | description                                   |
| --- | ------------ | ----------------- | --------------------------------------------- |
| *   | id_coord     | int               | Unique ID for each reference coordinate pair  |
|     | lon          | float             | aka x coord, CRS to be stored in `conf_t`     |
|     | lat          | float             | aka y coord, CRS to be stored in `conf_t`     |
|     | elevation    | float             | aka z coord, CRS to be stored in `conf_t`     |
|     | region       | enum              | region, determined at population time         |
|     | geom_point   | point             | xyz from above but as simple feature          |
|     | geom_polygon | polygon, nullable | If the point describes a surface, its polygon |

The `ref_coords` table specifies the basic coordinates at which the model is set up and run.
Because these coordinates will often also refer to a surface, a polygon describing each surface may be stored alongside the lat/lon coordinates.
This table is either constructed based on reference grid specification (e.g. existing LULC data) or derived from parameters (e.g. a hexagonal grid with edge length S and origin at (P, Q)).

## `periods`

| pk  | colname         | type              | description                                   |
| --- | --------------- | ----------------- | --------------------------------------------- |
| *   | id_period       | int               | Unique ID for each period                     |
|     | start           | date              | Inclusive boundary for start                  |
|     | end             | date              | Exclusive boundary for end                    |
|     | is_extrapolated | bool              | False if observation, true if extrapolated    |

This table identifies periods in the past and future.
It is populated from the default configuration, with a start and end date each for observation and extrapolation, and a time step.
Each period is left-inclusive, i.e. in case of doubt assigned to the anterior class in a transition, not the posterior.

## `lulc_data` + `lulc_meta`

`lulc_meta` describes metadata for each Land Use / Land Cover class.

| pk  | colname     | type | description                                               |
| --- | ----------- | ---- | --------------------------------------------------------- |
| *   | id_lulc     | int  | Unique ID for each land use class                         |
|     | name        | str  | Name for use in code and queries, e.g. `forest_dense`     |
|     | pretty_name | str  | Long name for plots/output e.g. _Dense/Old Growth Forest_ |
|     | description | str  | Long description / operationalisation                     |

`lulc_data` indicates that at a given place and time, a certain land use is detected/projected.
To transform these sparse data for a given id_period to a dense matrix, you would join the `id_lulc` to the `ref_coords`.
If `ref_coords` represents a dense raster, you can reshape the 1D-vector.
If `ref_coords` represents a sparse raster, you can use raster specs from the `config` table.
If `ref_coords` is irregular, you can rasterize according to your raster specs.

| uniqueness | colname   | type           | description                          |
| ---------- | --------- | -------------- | ------------------------------------ |
| *          | id_coord  | int            | PK from `ref_coords`                 |
| *          | id_lulc   | int            | PK from `lulc_meta`                  |
| *          | id_period | int            | PK from `periods`                    |
|            | date      | date, nullable | Exact date, if available [^datenull] |

[^datenull]: Some observational datasets, e.g. the Swiss [_Surface Statistics_](https://www.bfs.admin.ch/bfs/de/home/statistiken/raum-umwelt/nomenklaturen/arealstatistik.html), may have exact dates associated with individual `id_coord, id_lulc` combinations. This can potentially be useful for auxiliary data.

## `pred_data` + `pred_meta`

`pred_meta` describes metadata for each predictor.

| pk  | colname       | type          | description                                            |
| --- | ------------- | ------------- | ------------------------------------------------------ |
| *   | id_pred       | int           | Unique ID for each predictor                           |
|     | name          | str           | Name for use in code and queries, e.g. `distance_road` |
|     | pretty_name   | str           | Name of the predictor, e.g. _Distance To Closest Road_ |
|     | description   | str           | Long description / operationalisation                  |
|     | orig_format   | str           | Orig. format: "polygons, annual", "100m raster, daily" |
|     | url           | str           | Where the data were fetched (maybe validate URL)       |
|     | unit          | str, nullable | SI-compatible unit, nullable for categorical values    |
|     | factor_levels | map, nullable | {int: str} map to recover factor levels                |

`pred_data_float`, `pred_data_int`, `pred_data_bool` hold the according values.
`pred_data_int` also holds factor values.

| uniqueness | colname   | type             | description          |
| ---------- | --------- | ---------------- | -------------------- |
| *          | id_pred   | int              | PK from `pred_meta`  |
| *          | id_coord  | int              | PK from `ref_coords` |
| *          | id_period | int              | PK from `periods`    |
|            | value     | float, int, bool | Predictor value      |

## `trans_meta`

Relates land use classes to each other (henceforth _transitions_), including statistics about their frequency in the original data and, essentially, an indicator on whether they are viable for modelling.
Example of non-viability: A model may contain an "other" class that is valuable for a simplified representation of what an initial class might transition into.
Since this "other" class holds no information on what class may come next, the "other" class could only increase in area, but never decrease.
Another exemption for the viability of modelling a transition is because the set of observations may be too limited for statistical inference.

| pk  | uniqueness | colname           | type  | description                                                                   |
| --- | ---------- | ----------------- | ----- | ----------------------------------------------------------------------------- |
| *   |            | id_trans          | int   | Unique ID for each transition                                                 |
|     | *          | id_lulc_anterior  | int   | PK from `lulc_meta`, id before transition                                     |
|     | *          | id_lulc_posterior | int   | PK from `lulc_meta`, id after transition                                      |
|     |            | cardinality       | int   | How many times this transition occurred                                       |
|     |            | frequency_rel     | float | Frequency of this transition in relation to all transitions in this timestep? |
|     |            | frequency_abs     | float | Frequency of this transition in relation to all coordinates?                  |
|     |            | is_viable         | bool  | See explanation below                                                         |

## `trans_preds`

An m to n relation enumerates all the predictors useful for modelling a particular transition.
This table is populated by a feature selection step that precedes the actual model training.
In the absence of a feature selection step, it would default to the cartesian product of predictors and transitions.

| uniqueness | colname   | type             | description          |
| ---------- | --------- | ---------------- | -------------------- |
| *          | id_pred   | int              | PK from `pred_meta`  |
| *          | id_trans  | int              | PK from `trans_meta` |

## `intrv_data` + `intrv_meta`

Tables containing auxiliary information for _interventions_, that is: manipulations of LULC transition potential, or outright overrides of LULC change predictions.
`intrv_meta` describes metadata for each intervention.

| pk  | colname        | type      | description                                               |
| --- | -------------- | --------- | --------------------------------------------------------- |
| *   | id_intrv       | int       | Unique ID for each intervention                           |
|     | id_period_list | list(int) | Associated periods for intervention                       |
|     | id_trans_list  | list(int) | Associated transitions for intervention                   |
|     | name           | str       | Name for use in code and queries, e.g. `pa_expansion`     |
|     | pretty_name    | str       | Name of the intervention, e.g. _Protected Area Expansion_ |
|     | description    | str       | Long description / operationalisation                     |
|     | has_mask       | bool      | SI-compatible unit, nullable for categorical values       |
|     | params         | struct    | may also have to be JSON for unstructured params          |

`intrv_data` is used both for a mask: `(id_intrv, id_coord)` indicates a positive mask value, i.e. a given coordinate pair is affected by a given intervention.
If `params` is not NULL, it can be used to hold auxiliary values, as maps do not require the same keys on all rows.

| uniqueness | colname  | type          | description                       |
| ---------- | -------- | ------------- | --------------------------------- |
| *          | id_intrv | int           | PK from `pred_meta`               |
| *          | id_coord | int           | PK from `ref_coords`              |
|            | params   | Map, nullable | Auxiliary params for intervention |

## `trans_models`

Transition models: For each viable (id_trans, id_period), there may be multiple models in this table.
The table is populated in the following manner:

1. For each transition, split into a training and validation set
2. Try out many model specifications, write model and metadata to this table
3. Identify best performing models (group by `id_trans, id_period`; sort by `goodness_of_fit['some_metric']`; limit to 1)
4. Refit best models on full data

| colname         | type   | description                                                       |
| --------------- | ------ | ----------------------------------------------------------------- |
| id_trans        | int    | PK from `trans_meta`                                              |
| id_period       | int    | PK from `periods`                                                 |
| model_family    | str    | may also be enum; `rf, glm, bayesian`                             |
| model_params    | map    | Map of model (hyper) parameters                                   |
| goodness_of_fit | map    | Map of various measures of fit, e.g. [ROC AUC][rocauc]            |
| model_obj_part  | blob   | BLOB of serialized model object used to establish goodness of fit |
| model_obj_full  | blob   | BLOB of serialized model object used in extrapolation phase       |

[rocauc]: https://en.wikipedia.org/wiki/Receiver_operating_characteristic#Area_under_the_curve

##  `alloc_params`

| colname         | type | description                                                                    |
| --------------- | ---- | ------------------------------------------------------------------------------ |
| id_trans        | int  | PK from `trans_meta`                                                           |
| id_period       | int  | PK from `periods`                                                              |
| alloc_params    | map  | Map of allocation parameters                                                   |
| goodness_of_fit | map  | Map of various measures of fit, e.g. [dinamica-ego similarity index][simindex] |

[simindex]: https://dinamicaego.com/dokuwiki/doku.php?id=calc_reciprocal_similarity_map&s[]=similarity

The allocation strategy (e.g. establishment of new patches of a particular LULC, expansion of existing patches) stores parameters in this table, alongside a goodness of fit for each parameterization.

# Views

These may be employed once it emerges what data specific processing steps require.
