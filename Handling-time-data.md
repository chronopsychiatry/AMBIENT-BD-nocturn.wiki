## Computing average times

`mean_time` computes the average time from a vector of times in ISO8601 format. It returns the average time (single value) in format HH:MM.

```r
time_vector <- c("2025-04-08 23:00:00", "2025-04-09 01:00:00")
mean_time(time_vector)

#> "00:00"
```
