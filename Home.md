# What goes where?

The `evoland-plus` R package documentation follows the [Diátaxis](https://diataxis.fr/) framework; the wiki is only for [explanations](#explanation).

```mermaid
---
config:
  theme: neutral
  quadrantChart:
    chartWidth: 600
    chartHeight: 200
    pointRadius: 0
    quadrantTextTopPadding: 30
---
quadrantChart
    quadrant-1 "How-To Guides"
    Achieve a known goal: [0.75, 0.73]
    quadrant-2 Tutorials
    Learn about achievable analyses: [0.25, 0.73]
    quadrant-3 Explanation
    Inform about implementation details: [0.75, 0.23]
    quadrant-4 Reference
    Explain implementation rationale: [0.25, 0.23]
```

## Tutorials

Tutorials use a step by step list of instructions to showcase standard usage patterns, e.g. in the case of `evoland-plus` running an end-to-end analysis projecting future land use.
Such tutorials should be recorded in R **package vignettes**. Eventually, we will use [pkgdown](https://pkgdown.r-lib.org/) to make these vignettes available online.

## How-To

Once you know what you want to achieve, but still need a recipe for how to get there, a specific set of steps may be recorded in a **vignette or as an example usage in the package documentation**. Again, this will eventually be made available online.

## Reference

If you need to use a specific feature/function and want to know about detailed usage instructions, refer to the R **package documentation**.

## Explanation

Explanations should be given for how and why the software is designed as it is, which is **what this wiki is for**. Theoretical considerations regarding the problem domain are brought together with overarching design ideas, such as "Why do we represent climate data in a tabular format?" or "Why is model coupling approached through a database instead of an [FFI](https://en.wikipedia.org/wiki/Foreign_function_interface) or a messaging queue?"

Keeping most of the concrete documentation as part of the codebase makes it more likely that it is kept up to date.