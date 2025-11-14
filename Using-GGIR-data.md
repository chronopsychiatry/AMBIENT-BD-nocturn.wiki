[GGIR](https://wadpac.github.io/GGIR/index.html) is a widely used R package for processing of accelerometry data.

Its output data can be used in nocturn:

- The "day summary" results (output from parts 4 or 5) can be imported as sessions
- The "raw output" time-series (part 5) can be imported as epochs

The raw output is not produced by default by the GGIR pipeline. To enable it, set the option `save_ms5rawlevels` to `TRUE`. The output can then be found in meta/ms5.outraw (one folder by combination of MVPA parameters). The "behavioralcodes" file details the different codes for sleep and the different types of physical activity, which are displayed on the hypnogram figure.
