# Design Comparison with other Packages

Several other packages have to deal with presence/absence data and have made different design decisions to be easily used. Thus, for more coherence we can try to look at those designs and use similar ones in `outlieR`.

### `vegan`

Package vegan for **veg**etation **an**alysisis widely used in Community Ecology.

Functions implement a `parallel` argument to be able to use parallel processing. (see [their vignette](https://cran.r-project.org/web/packages/vegan/vignettes/decision-vegan.pdf)), it uses package `parallel` which uses `multicore` and `snow`.
