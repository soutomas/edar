# edar (development version)

## Minor improvements and fixes

* `label_src()` now includes argument `fcode` to extract file code from the file name. 

* `tab2v()` now includes argument `by="row"` for direction to calculate percentages. 

* `summ_by()` now defaults to `geo=TRUE`. 

# edar 0.0.8

## New features 

* New `gtsrc()` converts gtsummary object to flextable and add source label. 

* New `ftdoc()` saves flextable with label of output path. 

## Minor improvements and fixes

* `g*()` replaces the `geo_*()` family. 

# edar 0.0.7 

## New features 

* New `ggout()` saves ggplot with label of output path. 

* New `geo_mean()`, `geo_sd()` and `geo_cv()` for geometric mean, standard deviation and coefficient of variation. 

* New `tab2v()` produces tables for 2 variables. 

## Minor improvements and fixes

* `label_src()` and `ggsrc()` now defaults to `span=1`. 

* `summ_by()` output now contains geometric mean and CV. 

* `summ_by()` output now states `Median` instead of `Med`. 

* `summ_by()` and `summ_cat()` now includes an option for flextable printing.

* `ggsrc()` now defaults to left-aligned.

* `ggxy()` now defaults p-value precision to p=0.001.

# edar 0.0.6

* New `ggbox()`, `gghist()`, `ggtpp()`, `ggvio()` and `ggxy()` facilitate quick data visualisation. 

# edar 0.0.5

* First CRAN release.

