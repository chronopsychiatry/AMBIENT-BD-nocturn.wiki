## Loading data

For the data to be correctly loaded, the epoch and session data must be saved in .csv format, in the same folder. The sessions file must end with "_sessions_reports.csv", and the epochs file with "_epochs_data.csv".

Data can be loaded into AmbientViewer using the "Data Input" section:

![Ambient Viewer GUI with Data Input section highlighted](./resources/AV_InputData_highlight.png)

To load the data, select the folder containing the sessions and epochs .csv files using the "Select Folder" button.

Once a folder has been selected, datasets can be selected from the drop-down menu. Selecting a dataset will load both the session and epoch data.

<details>
<summary><b>Loading data on the command line</b></summary>

### Sessions

```r
sessions <- load_sessions(sessions_file)
```

Inputs:

- sessions_file: the path to the sessions .csv file

Outputs:

- A data.frame containing the session data

Details:

`load_sessions` reads the sessions csv file to a dataframe, and adds a `night` column to group the data. Nights are defined as ranging from 12pm to 12pm on the next day

- The 4th March 2025 at 12:30 will be classed as "night of the 2025-03-04"
- The 5th March 2025 at 11:50 will be classed as "night of the 2025-03-04"

### Epochs

```r
epochs <- load_epochs(epochs_file)
```

Inputs:

- epochs_file: the path to the epochs .csv file

Outputs:

- A data.frame containing the epoch data

A night column is added to the dataframe, similar to Sessions.

</details>

## Summary table

Once data has been loaded, a summary table will be displayed at the top of the app, showing the subject and device IDs, number of sessions recorded, average times at sleep onset and wakeup, and average duration of the sessions (in hours).

![Screen capture of the summary table in Ambient Viewer GUI](./resources/AV_Summary_highlight.png)

<details>
<summary><b>Displaying the summary table on the command line</b></summary>

```r
sessions_summary <- get_sessions_summary(sessions)
```

</details>
