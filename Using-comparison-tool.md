> The comparison tool is available in nocturn versions >= 1.2.0

The comparison tool is accessible by clicking on the "Comparison" tab in the app's top menu.

Its aim is to compare data recorded on the same night using multiple modalities (e.g. radar, actigraphy and sleep diary).

# Importing data

The currently loaded sessions are displayed in the left-hand panel, under "Loaded Sessions". If sessions were loaded in the main app interface (under "Import Data"), it will be visible here with the name "main".

To load other datasets to compare, click on "Browse" under "Add Sessions". If multiple files are selected at once, they will be concatenated into the same dataset. Each time "Browse" is clicked and a file selected, that file will be added to the list of loaded sessions. There is no limit on the number of loaded datasets.

![The Loaded Sessions section with 3 datasets loaded: Somnofy, Axivity and Diary](./resources/Loaded_sessions.png)

## Managing loaded sessions

In the loaded sessions list, 3 actions are available for each dataset:

- **Rename**: edit the name in the text box under "Name", and press `Enter` to validate. The dataset names will be used in the tables and figure legends
- **Set column names**: similar to the main app, column names can be set for each dataset individually. See [Adjusting to different column names](Adjusting-column-names) for more details.
- **Clear**: remove the dataset from the list of loaded sessions

## Filtering

Filters set in the "Filtering" tab will be applied to all loaded datasets, except the "Subject" filter.

Note: this only works if a "main dataset" has been loaded ("Import Data" tab).

# Summary tables

In the top part of the main app area, tables show summary statistics for each loaded dataset.

The "Bland-Altman statistics" table shows mean differences (+/- 95% confidence interval) for each dataset pair for the variables:

- Time at sleep onset
- Time at midsleep
- Time at wakeup
- Sleep duration

# Plots

In the bottom part of the main app area, plots can be generated to compare the different datasets. See below for more details.

## Timeseries

Similar to the main app's "Session Timeseries": a scatter plot with dates on the X-axis, and a custom value (numerical or time) on the Y-axis. Here, each colour on the plot represents a different dataset.

![A view of the timeseries tab of the comparison tool, with 3 datasets loaded](./resources/Timeseries_comparison.png)

Above the plot, drop-down menus allow setting the variables to plot for each dataset. Typically, this would be the same variable for each dataset, but they may be named differently.

The "Display" checkbox allows quickly turning on or off the display of the corresponding dataset on the plot.

The "Keep only nights in common" checkbox allows to only show nights where data is present for all (displayed) datasets. When the box is un-checked, all nights where there is data for at least one dataset are shown.

<details>
<summary><b>Scripts</b></summary>

After loading multiple sessions with `load_sessions()`:

```r
sessions_list <- list(sessions1, sessions2, sessions3)
variable <- list("time_at_midsleep", "midsleep", "time_midsleep")
plot <- plot_timeseries_comparison(sessions_list, variable, common_nights_only = FALSE)
```

If all sessions share the same variable name, a single string can be used as argument for `variable`:

```r
sessions_list <- list(sessions1, sessions2, sessions3)
variable <- "time_at_midsleep"
plot <- plot_timeseries_comparison(sessions_list, variable, common_nights_only = FALSE)
```

</details>

## Bland-Altman

A typical [Bland-Altman plot](https://en.wikipedia.org/wiki/Bland%E2%80%93Altman_plot), used to compare the deviation between two different measures of the same variable.

![A view of the Bland-Altman tab of the comparison tool, with "time_at_midsleep" compared for the Somnofy and Axivity datasets](./resources/Bland-Altman.png)

Select the two datasets to compare under "Sessions 1" and "Sessions 2", and the variable names under "Variable 1" and "Variable 2". The variables should be the same for both datasets, though they may have different names.

<details>
<summary><b>Scripts</b></summary>

After loading two different sessions datasets with `load_sessions()`:

```r
variable <- "time_at_midsleep"
plot <- plot_bland_altman(sessions_1, sessions_2, variable)
```

To use different variable names for each dataset, a list containing both names can be used (e.g. `variable <- list("time_at_midsleep", "midsleep_time"))`

</details>
