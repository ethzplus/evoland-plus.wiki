# Overview

The database will be a [DuckDB](https://duckdb.org/) file that includes the following information:

- `config_t`: Configuration & Parametrization (struct/json)
- `coords_t`: Landscape tessellation (base grid, polygons, centroids)
- `periods_t`: Time periods metadata
- `lulc_data_t` + `lulc_meta_t`: LULC data and metadata
- `pred_data_t` + `pred_meta_t`: Predictor data and metadata
- `trans_meta_t`: Transition metadata, indicating the viability of modelling them from a statistical or conceptual point
- `trans_preds_t`: Transitions and their associations to predictors (m to n relation)
- `intrv_data_t` + `intrv_meta_t`: Interventions (masks, values) with their parameters (struct/json)
  - Examples: Forced assignment of deglaciating areas, reduced likelihood of transition in protected areas
- `trans_models_t`: Storing model metadata and model objects.
- `alloc_params_t`: Storing the allocation parametrization

# Tables

```mermaid
erDiagram
    config_t {
        struct config
        blob r_obj
    }
    coords_t {
        int id_coord PK
        float lon
        float lat
        float elevation
        enum region
        polygon geom_polygon
    }
    periods_t {
        int id_period PK
        date start_date
        date end_date
        bool is_extrapolated
    }
    lulc_meta_t {
        int id_lulc PK
        string name
        string pretty_name
        string description
    }
    lulc_data_t {
        int id_coord
        int id_lulc
        int id_period
        date date
    }
    pred_meta_t {
        int id_pred PK
        string name
        string pretty_name
        string description
        string orig_format
        list url
        string unit
        map factor_levels
    }
    pred_data_t {
        int id_pred
        int id_coord
        int id_period
        float value
    }
    trans_meta_t {
        int id_trans PK
        int id_lulc_anterior
        int id_lulc_posterior
        int cardinality
        float frequency_rel
        float frequency_abs
        bool is_viable
    }
    trans_preds_t {
        int id_pred PK
        int id_trans PK
    }
    intrv_meta_t {
        int id_intrv PK
        list id_period_list
        list id_trans_list
        string name
        string pretty_name
        string description
        bool has_mask
        struct params
    }
    intrv_data_t {
        int id_intrv PK
        int id_coord PK
        map params
    }
    trans_models_t {
        int id_trans
        int id_period
        string model_family
        map model_params
        map goodness_of_fit
        blob model_obj_part
        blob model_obj_full
    }
    alloc_params_t {
        int id_trans
        int id_period
        map alloc_params
        map goodness_of_fit
    }

    lulc_data_t zero or more to 1 coords_t : "id_coord"
    lulc_data_t zero or more to 1 lulc_meta_t : "id_lulc"
    lulc_data_t zero or more to 1 periods_t : "id_period"

    pred_data_t zero or more to 1 pred_meta_t : "id_pred"
    pred_data_t zero or more to 1 coords_t : "id_coord"
    pred_data_t zero or more to 1 periods_t : "id_period"

    trans_meta_t zero or more to 1 lulc_meta_t : "id_lulc_anterior"
    trans_meta_t zero or more to 1 lulc_meta_t : "id_lulc_posterior"

    trans_preds_t zero or more to 1 pred_meta_t : "id_pred"
    trans_preds_t zero or more to 1 trans_meta_t : "id_trans"

    intrv_data_t zero or more to 1 intrv_meta_t : "id_intrv"
    intrv_data_t zero or more to 1 coords_t : "id_coord"

    trans_models_t zero or more to 1 trans_meta_t : "id_trans"
    trans_models_t zero or more to 1 periods_t : "id_period"

    alloc_params_t zero or more to 1 trans_meta_t : "id_trans"
    alloc_params_t zero or more to 1 periods_t : "id_period"
```

## `config_t`

| pk  | colname | type   | description                                                             |
| --- | ------- | ------ | ----------------------------------------------------------------------- |
|     | config  | struct | A JSON of configuration parameters                                      |
|     | r_obj   | blob   | A [qs](https://cran.r-project.org/package=qs) object for type stability |

This table is imported from a single YAML file.
To ensure that model parameters and data are kept in a compatible state, configuration/parameters should be read from this table.
This setup _can_ be used to validate the database state.

> Tacking additional scenarios onto the same database would require a host of additional assumptions about which parts of the database are tied to scenarios and which are not.

## `coords_t`

| pk  | colname      | type              | description                                   |
| --- | ------------ | ----------------- | --------------------------------------------- |
| \*  | id_coord     | int               | Unique ID for each reference coordinate pair  |
|     | lon          | float             | aka x coord, CRS to be stored in `config_t`   |
|     | lat          | float             | aka y coord, CRS to be stored in `config_t`   |
|     | elevation    | float, nullable   | aka z coord, CRS to be stored in `config_t`   |
|     | region       | enum, nullable    | region, determined at population time         |
|     | geom_polygon | polygon, nullable | If the point describes a surface, its polygon |

The `coords_t` table specifies the basic coordinates at which the model is set up and run.
Because these coordinates will often also refer to a surface, a polygon describing each surface may be stored alongside the lat/lon coordinates.
This table is either constructed based on reference grid specification (e.g. existing LULC data) or derived from parameters (e.g. a hexagonal grid with edge length S and origin at (P, Q)).

## `periods_t`

| pk  | colname         | type | description                                |
| --- | --------------- | ---- | ------------------------------------------ |
| \*  | id_period       | int  | Unique ID for each period                  |
|     | start_date      | date | Inclusive boundary for start               |
|     | end_date        | date | Exclusive boundary for end                 |
|     | is_extrapolated | bool | False if observation, true if extrapolated |

This table identifies periods in the past and future.
It is populated from the default configuration, with a start and end date each for observation and extrapolation, and a time step.
Each period is left-inclusive, i.e. in case of doubt assigned to the anterior class in a transition, not the posterior.

## `lulc_data_t` + `lulc_meta_t`

`lulc_meta_t` describes metadata for each Land Use / Land Cover class.

| pk  | colname     | type | description                                               |
| --- | ----------- | ---- | --------------------------------------------------------- |
| \*  | id_lulc     | int  | Unique ID for each land use class                         |
|     | name        | str  | Name for use in code and queries, e.g. `forest_dense`     |
|     | pretty_name | str  | Long name for plots/output e.g. _Dense/Old Growth Forest_ |
|     | description | str  | Long description / operationalisation                     |

`lulc_data_t` indicates that at a given place and time, a certain land use is detected/projected.
To transform these sparse data for a given id_period to a dense matrix, you would join the `id_lulc` to the `coords_t`.
If `coords_t` represents a dense raster, you can reshape the 1D-vector.
If `coords_t` represents a sparse raster, you can use raster specs from the `config` table.
If `coords_t` is irregular, you can rasterize according to your raster specs.

| uniqueness | colname   | type           | description                          |
| ---------- | --------- | -------------- | ------------------------------------ |
| \*         | id_coord  | int            | PK from `coords_t`                   |
| \*         | id_lulc   | int            | PK from `lulc_meta_t`                |
| \*         | id_period | int            | PK from `periods_t`                  |
|            | date      | date, nullable | Exact date, if available [^datenull] |

[^datenull]: Some observational datasets, e.g. the Swiss [_Surface Statistics_](https://www.bfs.admin.ch/bfs/de/home/statistiken/raum-umwelt/nomenklaturen/arealstatistik.html), may have exact dates associated with individual `id_coord, id_lulc` combinations. This can potentially be useful for auxiliary data.

## `pred_data_t` + `pred_meta_t`

`pred_meta_t` describes metadata for each predictor.

| pk  | colname       | type                          | description                                            |
| --- | ------------- | ----------------------------- | ------------------------------------------------------ |
| \*  | id_pred       | int                           | Unique ID for each predictor                           |
|     | name          | str                           | Name for use in code and queries, e.g. `distance_road` |
|     | pretty_name   | str                           | Name of the predictor, e.g. _Distance To Closest Road_ |
|     | description   | str, nullable                 | Long description / operationalisation                  |
|     | orig_format   | str, nullable                 | Orig. format: "polygons, annual", "100m raster, daily" |
|     | sources       | list of structs (url, md5sum) | Where the data were fetched (maybe validate URL)       |
|     | unit          | str, nullable                 | SI-compatible unit, nullable for categorical values    |
|     | factor_levels | map, nullable                 | {int: str} map to recover factor levels                |

`pred_data_t` is not actually a single table: multiple tables are employed to efficiently store different data types:
`pred_data_t_float`, `pred_data_t_int`, `pred_data_t_bool` hold the according values.
`pred_data_t_int` also holds factor values, see `factor_levels` above.

| uniqueness | colname   | type             | description           |
| ---------- | --------- | ---------------- | --------------------- |
| \*         | id_pred   | int              | PK from `pred_meta_t` |
| \*         | id_coord  | int              | PK from `coords_t`    |
| \*         | id_period | int              | PK from `periods_t`   |
|            | value     | float, int, bool | Predictor value       |

## `trans_meta_t`

Relates land use classes to each other (henceforth _transitions_), including statistics about their frequency in the original data and, essentially, an indicator on whether they are viable for modelling.
Example of non-viability: A model may contain an "other" class that is valuable for a simplified representation of what an initial class might transition into.
Since this "other" class holds no information on what class may come next, the "other" class could only increase in area, but never decrease.
Another exemption for the viability of modelling a transition is because the set of observations may be too limited for statistical inference.

> [!NOTE]
> The previous generation of evoland considered the viability of modelling a transition for each `id_period`.
> By tying the identity of a transition to a (training) period, we lose out on the data provided by previous periods.
> The identification of a transition with a period needs to be discussed.

| pk  | uniqueness | colname           | type  | description                                                                  |
| --- | ---------- | ----------------- | ----- | ---------------------------------------------------------------------------- |
| \*  |            | id_trans          | int   | Unique ID for each transition                                                |
|     | \*         | id_lulc_anterior  | int   | PK from `lulc_meta_t`, id before transition                                  |
|     | \*         | id_lulc_posterior | int   | PK from `lulc_meta_t`, id after transition                                   |
|     |            | cardinality       | int   | How many times this transition occurred                                      |
|     |            | frequency_rel     | float | Frequency of this transition in relation to all transitions in this timestep |
|     |            | frequency_abs     | float | Frequency of this transition in relation to all coordinates                  |
|     |            | is_viable         | bool  | See explanation                                                              |

## `trans_preds_t`

An m to n relation enumerates all the predictors useful for modelling a particular transition.
This table is populated by a feature selection step that precedes the actual model training.
In the absence of a feature selection step, it would default to the cartesian product of predictors and transitions.

| uniqueness | colname  | type | description            |
| ---------- | -------- | ---- | ---------------------- |
| \*         | id_pred  | int  | PK from `pred_meta_t`  |
| \*         | id_trans | int  | PK from `trans_meta_t` |

## `intrv_data_t` + `intrv_meta_t`

Tables containing auxiliary information for _interventions_, that is: manipulations of LULC transition potential, or outright overrides of LULC change predictions.
`intrv_meta_t` describes metadata for each intervention.

| pk  | colname        | type                          | description                                               |
| --- | -------------- | ----------------------------- | --------------------------------------------------------- |
| \*  | id_intrv       | int                           | Unique ID for each intervention                           |
|     | id_period_list | list(int)                     | Associated periods for intervention                       |
|     | id_trans_list  | list(int)                     | Associated transitions for intervention                   |
|     | name           | str                           | Name for use in code and queries, e.g. `pa_expansion`     |
|     | pretty_name    | str                           | Name of the intervention, e.g. _Protected Area Expansion_ |
|     | description    | str                           | Long description / operationalisation                     |
|     | sources        | list of structs (url, md5sum) | Where the data were fetched (maybe validate URL)          |
|     | params         | Map                           | may also have to be JSON for unstructured params          |

`intrv_data_t` is used both for the direct parameter storage and implicitly as a mask.
`(id_intrv, id_coord)` being defined indicates a positive mask value, i.e. a given coordinate pair is affected by a given intervention.
If `params` is not NULL, it can be used to hold auxiliary values, as maps do not require the same keys on all rows.

| uniqueness | colname  | type          | description                       |
| ---------- | -------- | ------------- | --------------------------------- |
| \*         | id_intrv | int           | PK from `pred_meta_t`             |
| \*         | id_coord | int           | PK from `coords_t`                |
|            | params   | Map, nullable | Auxiliary params for intervention |

## `trans_models_t`

Transition models: For each viable `(id_trans, id_period)`, there may be multiple models in this table.
The table is populated in the following manner:

1. For each transition, split into a training and validation set
2. Try out many model specifications, write model and metadata to this table
3. Identify best performing models (group by `id_trans, id_period`; sort by `goodness_of_fit['some_metric']`; limit to 1)
4. Refit best models on full data

| colname         | type | description                                                       |
| --------------- | ---- | ----------------------------------------------------------------- |
| id_trans        | int  | PK from `trans_meta_t`                                            |
| id_period       | int  | PK from `periods_t`                                               |
| model_family    | str  | may also be enum; `rf, glm, bayesian`                             |
| model_params    | map  | Map of model (hyper) parameters                                   |
| goodness_of_fit | map  | Map of various measures of fit, e.g. [ROC AUC][rocauc]            |
| model_obj_part  | blob | BLOB of serialized model object used to establish goodness of fit |
| model_obj_full  | blob | BLOB of serialized model object used in extrapolation phase       |

[rocauc]: https://en.wikipedia.org/wiki/Receiver_operating_characteristic#Area_under_the_curve

## `alloc_params_t`

| colname         | type | description                                                                    |
| --------------- | ---- | ------------------------------------------------------------------------------ |
| id_trans        | int  | PK from `trans_meta_t`                                                         |
| id_period       | int  | PK from `periods_t`                                                            |
| alloc_params    | map  | Map of allocation parameters                                                   |
| goodness_of_fit | map  | Map of various measures of fit, e.g. [dinamica-ego similarity index][simindex] |

[simindex]: https://dinamicaego.com/dokuwiki/doku.php?id=calc_reciprocal_similarity_map&s[]=similarity

The allocation strategy (e.g. establishment of new patches of a particular LULC, expansion of existing patches) stores parameters in this table, alongside a goodness of fit for each parameterization.

# Views

These may be employed once it emerges what data specific processing steps require.
