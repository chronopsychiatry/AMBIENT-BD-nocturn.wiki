## Sessions summary

`get_sessions_summary` returns a dataframe with a summary of session data. The dataframe contains the following columns:

- subject_id: the IDs of the subjects present in the data (separated by commas if there are several)
- device_id: the IDs of the devices present in the data (separated by commas if there are several)
- total_sessions: the total number of sessions in the data
- mean_sleep_onset: the average time at sleep onset
- mean_wakeup_time: the average time at wakeup
- mean_session_length: the average length of the sessions

```r
sessions_summary <- get_sessions_summary(sessions)
```
