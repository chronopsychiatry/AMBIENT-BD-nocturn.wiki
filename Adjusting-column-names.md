When importing data in nocturn (through the app or through the package functions), common column names will be detected and used; for example, `time_at_sleep_onset` or `time_in_bed`. If some of your data columns have names that are not automatically recognised, you can set them manually. See below for detailed instructions.

When a column name is recognised, it will be used to create a new column under the "nocturn name", as in the table below. This is to avoid overwriting the original data.

Note that when columns contain a numerical value representing a length of time, the assumed unit is **seconds**. The conversion to seconds is done automatically for some input types (e.g. GGIR).

If a required column is not present, but the necessary data is available, the column will be created upon data import. Setting a column name manually always takes precedence over the automatic calculation.

## Columns created upon import (if missing)

The tables below show columns that can be created upon data import if the required columns are present, as well as the method used for the calculation.

### Sessions

| Column              | Required                            | Method                                                                                                                                       |
|---------------------|-------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------|
| id                  | None                                | Numbers sessions consecutively, in the order they appear in the table (1, 2, 3...)                                                           |
| night               | session_start                       | Applies `group_sessions_by_night()`                                                                                                          |
| time_at_sleep_onset | session_start, sleep_onset_latency  | time_at_sleep_onset = session_start + sleep_onset_latency                                                                                    |
| sleep_onset_latency | session_start, time_at_sleep_onset  | Time difference between session_start and time_at_sleep_onset                                                                                |
| time_in_bed         | session_start, session_end          | Time difference between session_start and session_end                                                                                        |
| sleep_period        | time_at_sleep_onset, time_at_wakeup | Time difference between time_at_sleep_onset and time_at_wakeup. **Does not take into account awake periods between sleep onset and wakeup.** |
| time_at_midsleep    | time_at_sleep_onset, sleep_period   | time_at_midsleep = time_at_sleep_onset + (sleep_period / 2)                                                                                  |
| is_workday          | night                               | Work-free nights are those that start on Friday or Saturday. Other nights are considered work nights.                                        |

### Epochs

| Column | Required  | Method                            |
|--------|-----------|-----------------------------------|
| night  | timestamp | Applies `group_epochs_by_night()` |

## Setting custom column names

### nocturn app

Column names can be changed in the app after loading a csv file, using the "Set Column Names" buttons.

![nocturn Set Column Names button](./resources/Set_column_names_button.png)

This will open a menu with drop-down menus for each column name. Select appropriate column names from the list. Hover on the "i" for additional information.

![Set Column Names menu](./resources/Column_names_menu.png)

Once you have made changes, scroll down and click on "Save". Alternatively, click on "Cancel" to discard changes, or "Reset" to come back to the original values.

### nocturn functions

List of column names used in nocturn functions:

| Column name         | Description                                                                                                                                   |
|---------------------|-----------------------------------------------------------------------------------------------------------------------------------------------|
| id                  | Unique ID for each session                                                                                                                    |
| subject_id          | Unique ID for each subject                                                                                                                    |
| sex                 | Sex of the subject                                                                                                                            |
| birth_year          | Birth year of the subject                                                                                                                     |
| device_id           | Unique ID for the recording device                                                                                                            |
| session_start       | Start time of the sleep session (time at which the subject got in bed)                                                                        |
| session_end         | End time of the sleep session (time at which the subject got out of bed)                                                                      |
| time_at_sleep_onset | Time at which the subject fell asleep                                                                                                         |
| time_at_midsleep    | Mid-point between sleep onset and wakeup                                                                                                      |
| time_at wakeup      | Time at which the subject woke up                                                                                                             |
| sleep_onset_latency | Time between getting in bed and falling asleep                                                                                                |
| sleep_period        | Time between sleep onset and final wakeup                                                                                                     |
| time_in_bed         | Time between getting in bed and getting out of bed                                                                                            |
| is_workday          | Logical (True/False or 0/1) indicating whether the session took place on a workday                                                            |
| night               | Date of the night during which the sleep session took place (a sleep session that spans two days is recorded as belonging to the earlier one) |

Column names can be set with `set_colnames`.

```r
sessions <- set_colnames(sessions, col_names = list(time_in_bed = "time_in_bed_hours", birth_year="date.of.birth"))
```

Once column names have been set, they will be used by all nocturn functions.

If you frequently work with a data type whose column names are not automatically recognised by nocturn, please [open an issue](https://github.com/chronopsychiatry/AMBIENT-BD-nocturn/issues) to request them being added to pre-sets.
