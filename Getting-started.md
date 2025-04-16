## Loading data
For the data to be correctly loaded, the epoch and session data must be saved in .csv format, in the same folder. The sessions file must end with "_sessions_reports.csv", and the epochs file with "_epochs_data.csv".

Data can be loaded into AmbientViewer using the "Data Input" section:

![Ambient Viewer GUI with Data Input section highlighted](./resources/AV_InputData_highlight.png)

To load the data, select the folder containing the sessions and epochs .csv files using the "Select Folder" button.

Once a folder has been selected, datasets can be selected from the drop-down menu. Selecting a dataset will load both the session and epoch data.

<details>
<summary>Loading data on the command line</summary>

### Loading Session data
Session data can be loaded with the function `load_sessions`.

Inputs:
- sessions_file: the path to the sessions .csv file

Outputs:
- A data.frame containing the session data

Details:
`load_sessions` reads the sessions csv file to a dataframe, and adds a `night` column to group the data. Nights are defined as ranging from 12pm to 12pm on the next day
- The 4th March 2025 at 12:30 will be classed as "night of the 2025-03-04"
- The 5th March 2025 at 11:50 will be classed as "night of the 2025-03-04"

```r
sessions <- load_sessions(sessions_file)
```

### Loading Epoch data
Epoch data can be loaded with the function `load_epochs`.

Inputs:
- epochs_file: the path to the epochs .csv file

Outputs:
- A data.frame containing the epoch data

A night column is added to the dataframe, similar to Sessions.

```r
epochs <- load_epochs(epochs_file)
```

</details>

## Summary table
Once data has been loaded, a summary table will be displayed at the top of the app, showing the subject and device IDs, number of sessions recorded, average times at sleep onset and wakeup, and average duration of the sessions (in hours).

![Screen capture of the summary table in Ambient Viewer GUI](./resources/AV_Summary_highlight.png)

<details>
<summary>Displaying the summary table on the command line</summary>

### Sessions summary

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

</details>
