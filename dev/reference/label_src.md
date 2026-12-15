# Generate source file label

Generate a label with the current source file path and run time,
assuming that the source file is in the current working directory. In
interactive sessions, the function is designed to work in a script file
in RStudio and uses `rstudioapi` to get the file path. It will return
empty if run in the console directly.

## Usage

``` r
label_src(span = 1, omit = "", tz = TRUE, fname = FALSE, fcode = c(NA, NA))
```

## Arguments

- span:

  `<int>` Number of lines: either 1 or 2.

- omit:

  `<chr>` Text to omit from the label.

- tz:

  `<lgl>` `FALSE` to exclude time stamp.

- fname:

  `<lgl>` `TRUE` to return the base file name only.

- fcode:

  `<num>` A vector c(x,y) to indicate the position of the file name to
  extract as file code.

## Value

A label showing the source file path with a time stamp.

## Examples

``` r
label_src()
#> [1] "Source:\nRun: 2026-12-15 08:52:06 UTC"
label_src(tz=FALSE)
#> [1] "Source:"
label_src(fname=TRUE)
#> character(0)
label_src(fcode=c(1,8))
#> character(0)
```
