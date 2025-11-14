## Data import

Data can be loaded into AmbientViewer using the "Import Data" section:

![nocturn GUI with Data Import section selected](./resources/nocturn_import_data.png)

Two types of data tables can be loaded in nocturn: "Session" and "Epoch" data.

- Session data should contain one row per sleep session, with measurements such as the time at sleep onset and time at wakeup
- Epoch data should contain timestamped epochs, as well as sleep stage annotations for each epoch

Data can either be loaded as single files, or in "batch mode" to load several files (from the same folder) and concatenate their contents into a single table.

### Batch upload

- Select the "Batch upload" option in the data import menu
- Click "Browse..." and select the folder from which to import files
    - All files need to be in the same folder; sub-folders are not taken into account
- Optional: enter a filename pattern to match. For example:
    - `.csv` will only import csv files
    - `sessions` will only import files that have "sessions" in their name
- Click on "Load Session/Epoch data" to start the upload

Make sure column names are consistent across all imported files! Inconsistent column names can make the upload fail, or produce unexpected results.

## Example data

The Ambient Viewer package includes example session and epoch data. Click on the "Load Example Data" button to load them.

<details>
<summary><b>Loading data in scripts</b></summary>

### Sessions

```r
sessions <- load_sessions(sessions_file)
```

Inputs:

- sessions_file: the path to the sessions .csv file

Outputs:

- A data.frame containing the session data

Details:

`load_sessions` reads the sessions csv file to a dataframe, and will infer values where possible (e.g. if "time in bed" is not available in the data, it will be calculated from session start and session end values).

### Epochs

```r
epochs <- load_epochs(epochs_file)
```

Inputs:

- epochs_file: the path to the epochs .csv file

Outputs:

- A data.frame containing the epoch data

### Batch

```r
sessions <- load_batch(folder_path, pattern, type="sessions")
epochs <- load_batch(folder_path, pattern, type="epochs")
```

### Example data

```r
library(nocturn)
example_sessions
example_epochs
```

</details>

## Summary tables

Once data has been loaded, a summary table will be displayed at the top of the app, showing the number of sessions recorded, average times at sleep onset and wakeup, average time spent in bed, and sleep efficiency (if any information is not available, NA will be shown). A similar table will be shown for epochs.

![Screen capture of the summary table in Ambient Viewer GUI](./resources/Summary_tables.png)

<details>
<summary><b>Displaying the summary tables in scripts</b></summary>

```r
sessions_summary <- get_sessions_summary(sessions)
epochs_summary <- get_epochs_summary(epochs)
```

</details>
