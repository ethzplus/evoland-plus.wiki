The database is intended to be a reasonably small [DuckDB](https://duckdb.org/) file that includes the following information:

- `conf`: Configuration & Parametrization (struct/json)
- `ref_coords`: Landscape tessellation (base grid, polygons, centroids)
- `periods`: Time periods metadata
- `lulc_data` + `lulc_meta`: LULC data and metadata
- `pred_data` + `pred_meta`: Predictor data and metadata
- `trans_meta`: Transition metadata, indicating the viability of modelling them from a statistical or conceptual point
- `trans_preds`: Transitions and their associations to predictors (m to n relation)
- `intv_data` + `intv_meta`: Interventions (masks, values) with their parameters (struct/json)
    - Examples: Forced assignment of deglaciating areas, reduced likelihood of transition in protected areas
- `transition_models`: Storing model metadata and model objects.
- `allocation_params`: Storing the allocation parametrization

# Tables

## `conf`

This table is imported from a YAML or JSON config file.
To ensure that model parameters and data are kept in a compatible state, configuration/parameters should be read from this table.
When the config is changed and imported again, this setup _can_ be used to avoid footguns like incompatible parametrizations, e.g. checking that a given data source has indeed been imported from the same exact URL indicated in the config file.

**Primary key:** `default` or a scenario name

## `ref_coords`

The `ref_coords` table specifies the basic coordinates at which the model is set up and run.
Because these coordinates will often also refer to a surface, a polygon describing each surface may be stored alongside the lat/lon coordinates.
This table is either constructed based on reference grid specification (e.g. existing LULC data) or derived from parameters (e.g. a hexagonal grid with edge length S and origin at (P, Q)).

**Primary key:** `id_coord`

## `periods`

This table identifies periods in the past and future.
It specifies start and endpoint of a period, and whether it is extrapolated or not.
It is built from available observation periods

**Primary key:** `id_period`

## `lulc_data` + `lulc_meta`

Contains land use / land cover data.
Each row is unique by a tuple of `(id_coord, date, id_lulc)`.
The presence of a row is a positive indicator that a given `id_coord` has a given `id_lulc` at `date`.

**Primary key:** `id_lulc` for the metadata: one ID per land use /cover class

## `pred_data` + `pred_meta`

Contains land use / land cover data.
Each row is unique by a tuple of `(id_coord, date, id_lulc)`.
The presence of a row is a positive indicator that a given `id_coord` has a given `id_lulc` at `date`.

**Primary key:** `id_lulc` for the metadata: one ID per land use /cover class

# Views

These may be employed once it emerges what data specific processing steps require.
