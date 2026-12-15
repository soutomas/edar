# Changelog

## edar (development version)

### Minor improvements and fixes

- [`label_src()`](https://soutomas.github.io/edar/dev/reference/label_src.md)
  now includes argument `fcode` to extract file code from the file name.

- [`tab2v()`](https://soutomas.github.io/edar/dev/reference/tab2v.md)
  now includes argument `by="row"` for direction to calculate
  percentages.

- [`summ_by()`](https://soutomas.github.io/edar/dev/reference/summ_by.md)
  now defaults to `geo=TRUE`.

## edar 0.0.8

CRAN release: 2026-11-14

### New features

- New
  [`gtsrc()`](https://soutomas.github.io/edar/dev/reference/gtsrc.md)
  converts gtsummary object to flextable and add source label.

- New
  [`ftdoc()`](https://soutomas.github.io/edar/dev/reference/ftdoc.md)
  saves flextable with label of output path.

### Minor improvements and fixes

- `g*()` replaces the `geo_*()` family.

## edar 0.0.7

CRAN release: 2026-05-24

### New features

- New
  [`ggout()`](https://soutomas.github.io/edar/dev/reference/ggout.md)
  saves ggplot with label of output path.

- New `geo_mean()`, `geo_sd()` and `geo_cv()` for geometric mean,
  standard deviation and coefficient of variation.

- New
  [`tab2v()`](https://soutomas.github.io/edar/dev/reference/tab2v.md)
  produces tables for 2 variables.

### Minor improvements and fixes

- [`label_src()`](https://soutomas.github.io/edar/dev/reference/label_src.md)
  and
  [`ggsrc()`](https://soutomas.github.io/edar/dev/reference/ggsrc.md)
  now defaults to `span=1`.

- [`summ_by()`](https://soutomas.github.io/edar/dev/reference/summ_by.md)
  output now contains geometric mean and CV.

- [`summ_by()`](https://soutomas.github.io/edar/dev/reference/summ_by.md)
  output now states `Median` instead of `Med`.

- [`summ_by()`](https://soutomas.github.io/edar/dev/reference/summ_by.md)
  and
  [`summ_cat()`](https://soutomas.github.io/edar/dev/reference/summ_cat.md)
  now includes an option for flextable printing.

- [`ggsrc()`](https://soutomas.github.io/edar/dev/reference/ggsrc.md)
  now defaults to left-aligned.

- [`ggxy()`](https://soutomas.github.io/edar/dev/reference/ggxy.md) now
  defaults p-value precision to p=0.001.

## edar 0.0.6

CRAN release: 2025-11-25

- New
  [`ggbox()`](https://soutomas.github.io/edar/dev/reference/ggbox.md),
  [`gghist()`](https://soutomas.github.io/edar/dev/reference/gghist.md),
  [`ggtpp()`](https://soutomas.github.io/edar/dev/reference/ggtpp.md),
  [`ggvio()`](https://soutomas.github.io/edar/dev/reference/ggvio.md)
  and [`ggxy()`](https://soutomas.github.io/edar/dev/reference/ggxy.md)
  facilitate quick data visualisation.

## edar 0.0.5

CRAN release: 2025-10-29

- First CRAN release.
