## Sleep Clock

The sleep clock shows the time at sleep onset (purple dots) and wake-up (orange dots) to illustrate their variability. The position of the dots relative to the centre varies with the date of the sessions, and the curved lines highlight the session lengths.

![Example of a sleep clock plot](./resources/Sleep_clock.png)

Original design by [Cathy Wyse](https://github.com/chronopsychiatry/Clock-Plots).

<details>
<summary><b>Scripts</b></summary>

```r
plot <- plot_sleep_clock(sessions)
```

</details>

## Sleep Spiral

The sleep spiral shows the awake and sleep times (from epoch data) over several nights. Each turn of the spiral corresponds to 24 hours, with awake time shown in orange, and the different sleep phases in purple.

![Example of a sleep spiral plot](./resources/Sleep_spiral.png)

Original design by [Cathy Wyse](https://github.com/chronopsychiatry/Sleep-Spirals).

<details>
<summary><b>Scripts</b></summary>

```r
plot <- plot_sleep_spiral(epochs)
```

</details>

## Sleep onset & Wakeup

The average sleep onset and wakeup times graph shows the average times at which the subject fell asleep and woke up, averaged either:

- Night by night (in that case the value is expected to be the result of a single sleep session)
- By day of the week (Monday to Sunday)
- By week vs. weekend

![Example of a Sleep onset & wakeup plot](./resources/Bedtime_waketime.png)

<details>
<summary><b>Scripts</b></summary>

```r
# Group by night
plot <- plot_bedtimes_waketimes(sessions, groupby = "night")

# Group by day of the week
plot <- plot_bedtimes_waketimes(sessions, groupby = "weekday")

# Group by week/weekend
plot <- plot_bedtimes_waketimes(sessions, groupby = "workday")
```

</details>

## Sleep times distributions

The sleep times distributions graphs show the distributions of sleep onset, mid-sleep and wakeup times across all sessions.

The distributions can be shown as:

- Boxplots
- Histograms
- Kernel densities

![Example of kernel densities for sleep times](./resources/Sleeptimes_KDE.png)

In addition, the "Circular" checkbox can be used to convert plots to circular coordinates.

![Example of circular densities for sleep times](./resources/Sleeptimes_circular_KDE.png)

<details>
<summary><b>Scripts</b></summary>

```r
# Set `circular = TRUE` in any of these functions to produce the circular coordinates plots

# Boxplot
plot <- sleeptimes_boxplot(sessions, circular = FALSE)

# Histogram
plot <- sleeptimes_histogram(sessions, circular = FALSE)

# Densities
plot <- sleeptimes_densities(sessions, circular = FALSE)
```

</details>

## Sleep Bubbles

The sleep bubbles illustrate the duration of sleep over several days. Their colour changes from blue to green according to sleep duration, or grey if they correspond to a session of less than 6 or more than 9 hours of sleep. The grey area illustrate the 6-9 hour time window.

![Example of a sleep bubbles plot](./resources/Sleep_bubbles.png)

Original design by [Cathy Wyse](https://github.com/chronopsychiatry/Clock-Plots).

<details>
<summary><b>Scripts</b></summary>

```r
plot <- plot_sleep_bubbles(sessions)
```

</details>

## Hypnogram

A hypnogram showing the different sleep phases over time.

![Example of a hypnogram](./resources/Hypnogram.png)

<details>
<summary><b>Scripts</b></summary>

```r
plot <- plot_hypnogram(epochs)
```

</details>

## Session timeseries

A plot showing the evolution of different session variables over days. The variable to be displayed can be selected using the Select Variable menu.

Tip: typing keywords in the Select Variable menu will search matching variables.

The Exclude Zero Values box can be checked to remove all 0 values from the plot.

![Example sessions timeseries plot](./resources/Sessions_timeseries.png)

<details>
<summary><b>Scripts</b></summary>

```r
plot <- plot_timeseries_sessions(sessions, variable = "temperature_filtered_mean", exclude_zero = FALSE)
```

</details>

## Epochs timeseries

A plot showing the evolution of epoch variables over time (12pm to 12pm, next day). Similarly to the Sessions timeseries, the variable to plot can be selected using the Select Variable menu, and zero values can be removed by ticking the corresponding box. Each day included in the data will be plotted as a line of a different colour.

![Example epochs timeseries plot](./resources/Epochs_timeseries.png)

<details>
<summary><b>Scripts</b></summary>

```r
plot <- plot_timeseries(epochs, variable = "temperature_ambient_mean", exclude_zero = TRUE)
```

</details>

## Customising plots in scripts

All plot functions return a ggplot2 object which can be further edited.

For example, this code snippet imports session data, plots a sleep clock and changes the plot title:

```r
plot <- plot_sleep_clock(example_sessions) +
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
