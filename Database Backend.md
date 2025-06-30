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

**Primary key:** `default` or a scenario name

This table is imported from a YAML or JSON config file.
To ensure that model parameters and data are kept in a compatible state, configuration/parameters should be read from this table.
When the config is changed and imported again, this setup _can_ be used to avoid footguns like incompatible parametrizations, e.g. checking that a given data source has indeed been imported from the same exact URL indicated in the config file.

## `ref_coords`

**Primary key:** `id_coord`

The `ref_coords` table specifies the basic coordinates at which the model is set up and run.
Because these coordinates will often also refer to a surface, a polygon describing each surface may be stored alongside the lat/lon coordinates.
This table is either constructed based on reference grid specification (e.g. existing LULC data) or derived from parameters (e.g. a hexagonal grid with edge length S and origin at (P, Q)).

## `periods`

**Primary key:** `id_period`

This table identifies periods in the past and future.
It specifies start and endpoint of a period, and whether it is extrapolated or not.
It is built from available observation periods

## `lulc_data` + `lulc_meta`

**Primary key:** `id_lulc` for the metadata: one ID per land use /cover class

Contains land use / land cover data.
Each row is unique by a tuple of `(id_coord, date, id_lulc)`.
The presence of a row is a positive indicator that a given `id_coord` has a given `id_lulc` at `date`.

## `pred_data` + `pred_meta`

**Primary key:** `id_lulc` for the metadata: one ID per land use /cover class

Contains land use / land cover data.
Each row is unique by a tuple of `(id_coord, date, id_lulc)`.
The presence of a row is a positive indicator that a given `id_coord` has a given `id_lulc` at `date`.

## `trans_meta`

**Primary key:** `id_trans`: one ID per prior/posterior land use class transition

Relates land use classes to each other (henceforth _transitions_), including statistics about their frequency in the original data and, essentially, an indicator on whether they are viable for modelling.
Example of non-viability: A model may contain an "other" class that is valuable for a simplified representation of what an initial class might transition into.
Since this "other" class holds no information on what class may come next, the "other" class could only increase in area, but never decrease.
Another exemption for the viability of modelling a transition is because the set of observations may be too limited for statistical inference.

## `trans_preds`

An m to n relation enumerates all the predictors useful for modelling a particular transition.
This table is populated by a feature selection step that precedes the actual model training.

## `intrv_data` + `intrv_meta`

**Primary key:** `id_intrv`: one ID per intervention

Tables containing auxiliary information for _interventions_, that is: manipulations of LULC transition potential, or outright overrides of LULC change predictions.

## `trans_models`

Transition models: For each viable (id_trans, id_period), there may be multiple models in this table.
The table is populated in the following manner:

1. For each transition, split into a training and validation set
2. Try out many model specifications, write model and metadata to this table
3. Identify best performing models (group by, sort by, limit 1)
4. Refit best models on full data

##  `alloc_params`

The allocation strategy (e.g. establishment of new patches of a particular LULC, expansion of existing patches) stores parameters in this table, alongside a goodness of fit for each parameterization.

# Views

These may be employed once it emerges what data specific processing steps require.
