# Design Comparison with other Packages

Several other packages have to deal with presence/absence data and have made different design decisions to be easily used. Thus, for more coherence we can try to look at those designs and use similar ones in `outlieR`.

### `vegan`

Package vegan for **veg**etation **an**alysisis widely used in Community Ecology.

Functions implement a `parallel` argument to be able to use parallel processing. (see [their vignette](https://cran.r-project.org/web/packages/vegan/vignettes/decision-vegan.pdf)), it uses package `parallel` which uses `multicore` and `snow`.

### `ecodist`

It is a package to compute ecological relevant distances on relevés data.

Its function `crosstab()` let you transform a field table to a matrix (from function example):

```r
library(ecodist)

plotnames <- sort(rep(1:5, 6))
speciesnames <- rep(c("A", "B", "C"), 10)
freqdata <- runif(30)

# number of samples of each species and plot
crosstab(plotnames, speciesnames)

# mean frequency by species and plot
crosstab(plotnames, speciesnames, freqdata, type="mean")
```

`distance()` function with a wide variety of distances, however function help precises "[distance()] is not an efficient choice for use with large matrices."

### `vegetarian`

Package to compute diversity metrics on species.

Uses matrix where **rows =** sites and **columns =** species.

### `FD`

In `fdisp()` functions **rows =** sites and **columns =** species.

### `netassoc`

In `make_netassoc_network()` function, **rows =** species, and **columns =** sites.