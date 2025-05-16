Most plots in Ambient Viewer have a "Colour by" drop-down menu. You can use it to change the colormap for the current plot, for example to show the manual annotations from the [Annotation tab](Annotations).

![Sleep clock coloured according to custom annotations](./resources/Sleep_clock_annotation.png)

You can also colour the plot according to other columns in the data.

![Sleep clock coloured according to is_workday](./resources/Sleep_clock_is_workday.png)

<details>
<summary><b>Changing plot colours on the command line</b></summary>

The following plotting functions can take a `color_by` argument:

- `plot_sleep_clock`
- `plot_sleep_spiral`
- `plot_bedtimes_waketimes`
- `plot_sleep_bubbles`
- `plot_timeseries_sessions`
- `plot_timeseries`

Pass the column name to use for the colour mapping, as in the example below:

```r
plot <- plot_sleep_clock(example_sessions, color_by = "is_workday")
```

Omitting the argument or passing "default" will use the default colour scheme of the figure.

</details>
