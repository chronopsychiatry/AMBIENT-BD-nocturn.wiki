## Visualisations

All plots available in the Ambient Viewer app can be reproduced on the command line. The functions take either sessions or epoch data as input, depending on which one is used in the plot. All plot functions return a plot object which can be further edited, and which must be printed to display the plot (see example below).

Available plots include:

- Sleep spiral: `plot_sleep_spiral(epochs)`
- Sleep clock: `plot_sleep_clock(sessions)`
- Sleep bubbles: `plot_sleep_bubbles(sessions)`
- Sleep stages: `plot_sleep_stages(epochs)`
- Session timeseries: `plot_timeseries_sessions(sessions)`
- Epoch timeseries: `plot_timeseries(epochs)`

Please refer to [Visualisations](Visualisations) for more detailed descriptions of the plots.

Example of importing data, plotting a sleep clock and changing the plot title:

```r
sessions <- load_sessions("path/to/sessions.csv")
plot <- plot_sleep_clock(sessions) +
  ggplot2::ggtitle("Sleep onset and wake times") +
  ggplot2::theme(
    plot.title = ggplot2::element_text(
      hjust = 0.5,
      face = "bold",
      size = 24
    )
  )

print(plot)
```
