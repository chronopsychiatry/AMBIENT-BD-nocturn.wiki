## Loading Session data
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

## Loading Epoch data
Epoch data can be loaded with the function `load_epochs`.

Inputs:
- epochs_file: the path to the epochs .csv file

Outputs:
- A data.frame containing the epoch data

Details:
`load_epochs` reads the epochs csv file to a dataframe, and adds a `night` column to group the data. Nights are defined as ranging from 12pm to 12pm on the next day
- The 4th March 2025 at 12:30 will be classed as "night of the 2025-03-04"
- The 5th March 2025 at 11:50 will be classed as "night of the 2025-03-04"

```r
epochs <- load_epochs(epochs_file)
```
