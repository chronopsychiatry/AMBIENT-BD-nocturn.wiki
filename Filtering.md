## Filtering Session data

### Removing sessions with no sleep
`remove_sessions_no_sleep` removes all sessions where sleep_period is 0.

```r
sessions <- remove_sessions_no_sleep(sessions)
```

### Filter sessions according to time spent in bed
`The function ``set_min_time_in_bed` removes all sessions where the subject spent less than the defined number of hours in bed.

Inputs:
- sessions: the sessions dataframe
- min_time_in_bed: the minimum time in bed (in hours) for the session to be kept

```r
sessions <- set_min_time_in_bed(sessions, min_time_in_bed = 2)
```

### Filter sessions according to their start time
`set_session_start_time_range` removes all sessions where the start time is not in the defined bounds.

Inputs:
- sessions: the sessions dataframe
- from_time: lower bound for the time range (format HH:MM)
- to_time: higher bound for the time range (format HH:MM)

```r
sessions <- set_session_start_time_range(sessions, from_time = "20:00", to_time = "06:00")
```

### Filter sessions according to the time at sleep onset
`set_session_start_time_range` removes all sessions where the time at sleep onset is not in the defined bounds.

Inputs:
- sessions: the sessions dataframe
- from_time: lower bound for the time range (format HH:MM)
- to_time: higher bound for the time range (format HH:MM)

```r
sessions <- set_session_sleep_onset_range(sessions, from_time = "20:00", to_time = "06:00")
```

### Select specific subjects
If the session data contains several subjects, they can be selected by ID using `select_subjects`.

Inputs:
- sessions: the sessions dataframe
- subject_ids: either a single subject ID (e.g. "sub_01JNDH3Z5NP0PSV82NFBGPV31X") or a list of subject IDs

```r
sessions <- select_subjects(sessions, subject_ids = c("sub_01JNDH3Z5NP0PSV82NFBGPV31X", "sub_04TGSD8Q5NP0PSV82BHDSOO65Q"))
```

### Select specific devices
If the session data contains several devices, they can be selected by serial number using `select_devices`.

Inputs:
- sessions: the sessions dataframe
- device_ids: either a single device ID (e.g. "VTGVSRTHCA") or a list of device IDs

```r
sessions <- select_devices(sessions, device_ids = c("VTGVSRTHCA", "VTUDPMSJFT"))
```

## Filtering Epoch data
Epoch data can be filtered to remove all sessions that are not present in the Sessions dataframe, using the `filter_epochs_from_sessions` function.

```r
epochs <- filter_epochs_from_sessions(epochs, sessions)
```

## Compliance
Get the table of duplicate sessions per night with the `get_non_complying_sessions` function.

```r
compliance_table <- get_non_complying_sessions(sessions)
```