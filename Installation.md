Welcome to the leo.gwas wiki!

For the most up-to-date installation guide, please refer to the official tutorial: https://laleoarrow.github.io/leo.gwas/articles/installation.html

The leo.gwas denpends on quite a lot package, some of which can be difficult to install. If you encounter difficulties in installation, it is recommended to build all depend packages first. Some example are shown below.

```{R}
options(timeout = 1000000)
devtools::install_github("laleoarrow/leo.gwas")
pak::pkg_install("github::laleoarrow/leo.gwas")

# if not lucky
remotes::install_github("MRCIEU/TwoSampleMR")
devtools::install_github("explodecomputer/plinkbinr")
BiocManager::install("minfi")

# https://catboost.ai/docs/en/installation/r-installation-binary-installation
remotes::install_github("catboost/catboost", subdir = "catboost/R-package")

devtools::install_github('VPetukhov/ggrastr', build_vignettes = F)
```
