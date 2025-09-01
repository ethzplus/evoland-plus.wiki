# R Package Structure

The structure indicated in [[Database Backend]] can theoretically be edited by any software capable of writing to DuckDB.
However, a language agnostic representation of statistical model objects (e.g. random forests) is out of scope.
Hence, a concrete implementation needs to be tied to a specific software environment.
The implementation of the logic will be in R and will be organised in a package structure.

See the [[package dev intro|#very-short-intro-to-r-package-development]] for an overview and principles.
See the [[three phases|#three-phases-preparation-calibration-prediction-allocation]] for an outline of what package functions are associated with which phase.

## Classes of R Package

### Database Class `evoland_db`

This is an R6 object representing a duckdb database connection.
It has the following methods: `initialize`, `commit`, `fetch`.

- `initialize` has the arguments `path (str)` and `write (bool)`, automatically called when creating a new object.
    - If `path` exists, register a connection object. `write = FALSE` requires this.
    - If `path` does not exist, set up a new database using a SQL schema derived from [[Database Backend]].

- `commit` has the arguments `x` and `mode`.
    - The `mode` can be set to append, upsert, or overwrite. Defaults to append.
    - The most specific S3 class of `x` is used to determine the targeted table. See [[below|#table-classes]].
    - Database consistency checks are deferred to the database, e.g. `lulc_data_t` can only be inserted after `lulc_meta_t` has been written to the database due to the foreign key constraint.
    - The method is called for its side-effects on the database and returns NULL on successful completion. It does not try to catch exceptions.

- `fetch` has the argument `x (str)` and `where (str)`; used to retrieve table objects from the DB.
    - `x` is the name of a database object, either table or view.
    - `where` is a SQL where query
    - This method returns a database object in the S3 class it belongs to, see below.

### Table Classes

Each table in the schema has corresponding a corresponding S3 class that inherits from `data.table`.
Tightly coupled tables, such as `lulc_meta_t` and `lulc_data_t` are implemented in the same file, each of the format `lulc_tables.r`.
Creating a new object is done by a method of the same name, for instance `lulc_meta_t(x)` where x is an object that can be coerced to `data.table`.
Upon creation, only a cheap check is done whether the data types can be coerced to the expected types.
No further integrity checks are done at this stage.
A specific S3 print method is implemented for each class to show a) class, b) table dimensions, c) each columns' first 5 elements and type.

## Three phases: Preparation, Calibration, Prediction + Allocation

The package must support at least the three phases of preparation (wherein data gets marshalled into the database), calibration (wherein suitable predictor variables get selected, encoded in predictive models, and the statistical parameters of the allocation algorithm get determined), and finally, prediction + allocation.

### Preparation

A typical workflow for populating each table could look as follows:

```r
lulc_meta_t <- get_arealstatistik_meta()
lulc_data_t <- get_arealstatistik_data()
db <- evoland_db$new("somefile.duckdb")
db$commit(lulc_meta_t, mode = "overwrite")
db$commit(lulc_data_t, mode = "append")
```

Due to the heterogeneity of data sources, it' easiest to implement each initial data fetching function per data source, e.g. the [Arealstatistik](https://www.bfs.admin.ch/bfs/de/home/dienstleistungen/geostat/geodaten-bundesstatistik/boden-nutzung-bedeckung-eignung/arealstatistik-schweiz.html) in Switzerland would be one set of functions, while the [CORINE](https://land.copernicus.eu/en/products/corine-land-cover) data would be read by quite different functions.

### Calibration Phase

The calibration phase needs to accomplish the following:

1. Select predictive features using
2. Train Markovian Models
3. Parametrize allocation strategy

### Prediction + Allocation

This relies on the same logic required for the parametrization of the allocation strategy, as there is no good enough statistical approximation for estimating these parameters.
The only difference is that the model is evaluated recursively instead of for a single time step that can be verified against observed data.

## Very Short Intro to R Package Development

It's generally easiest to follow the structures shown in [Hadley Wickham's and Jennifer Bryan's R Packages](https://r-pkgs.org/).

### File Structure

- `DESCRIPTION` holds metadata and declares dependencies _but does not import them_.
- `NAMESPACE` exports and imports objects out of and into the package [namespace](https://adv-r.hadley.nz/environments.html?q=namesp#namespaces). We use [roxygen2](https://roxygen2.r-lib.org/) to populate this file.
- `LICENSE.md` holds a license text. I propose we use the [AGPL](https://www.gnu.org/licenses/why-affero-gpl.html).
- `README.md` should welcome developers, who we can assume to be identical with users for now.
- `R/` contains all exportable R logic. No nested directories are allowed.
- `src/` may be used for compiled languages. Can be used for vendoring in larger C dependencies, see e.g. [tidyverse/vroom](https://github.com/tidyverse/vroom/tree/main/src).
- `man/` and `vignettes/` contain manual pages and vignettes respectively. The former is populated using roxygen. The latter can be written in quarto's markdown.
- `data-raw/` contains logic to populate `data/`, used to deliver (really small) sample datasets.
- `inst/` contains any data that should be available verbatim when the package is installed. Examples: very small sample raw data sets, auxiliary scripts in other languages (sql, xsl...).
- `.Rbuildignore` indicates which files from the source package structure should not be included in built/installed packages. _Note that you should still avoid large volumes of data in your development directory, because the data only gets ignored after being copied to a temporary build dir._

While the `.Rbuildignore` offers a tempting option for just packing in development files like custom `.Rprofile` and `renv.lock` files, or IDE specific `.Rproj` or `.vscode/` configuration, it seems like good etiquette to not force your development habits on others.
An exception is in generally applicable `air.toml` (see below) and the (theoretically) IDE agnostic [`.devcontainer/`](https://containers.dev/) for bundling complex system dependencies.

### Coding Style

The style should follow the [tidyverse styleguide](https://style.tidyverse.org/).
The code should be autoformatted before committing using [air](https://github.com/posit-dev/air/).
The configuration for the latter is in `air.toml`.

### Dependency Management

The dependencies used in the package are declared in `DESCRIPTION`, see the [R Packages chapter](https://r-pkgs.org/description.html).
As is more fully described there, dependencies should be kept minimal.
Apart from `Depends: R (>= 4.2)` for syntactical sugar (native pipe, anon. functions), all other packages should be placed in `Imports`.
The roxygen `@importFrom` should be used for functions that are called so often that the `package::function()` syntax becomes cumbersome.

Tentatively, the package will build on [tidymodels](https://www.tidymodels.org/) packages, even though it leads to a large amount of recursive dependencies, and thus eventual breakage[^lifecycle].

Serialization of objects benefits hugely from the [`qs`](https://github.com/qsbase/qs) package.

[^lifecycle]: The tidyverse packages have a nasty habit of making breaking changes. What could make this clearer than the existence of the [`lifecycle`](https://github.com/r-lib/lifecycle) package. Also check out the [tinyverse](https://www.tinyverse.org/).
