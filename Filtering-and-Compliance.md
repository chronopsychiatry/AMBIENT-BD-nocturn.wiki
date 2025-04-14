## Data filtering

The filtering panel allows to set the following filters:

- Restricting the date range covered by the data (defaults to all available data)
- Removing sessions where the sleep onset is outside of a certain time window
  - e.g. adjust the slider to `[20, 6]` to only keep sessions where sleep onset is between 8pm and 6am
- Removing sessions where the subject has spent less than a certain time in bed
  - e.g. adjust the slider to `2h` to remove sessions where the subject spent less than 2 hours in bed

Whenever a filter is changed, all data tables and figures will be automatically updated. Moreover, filtering sessions will automatically remove epoch data associated with these sessions.

The filtered data can be downloaded in .csv format by clicking the "Filtered Sessions" and "Filtered Epochs" buttons in the Data Export section.

![Ambient Viewer GUI with Data Export section highlighted](./resources/AV_DataExport_highlight.png)

## Compliance

The goal of the compliance section is to check if there are "duplicate sessions" in the data, i.e. multiple sessions on the same night. If there are duplicate sessions with the current filtering parameters, the "Compliance" tab will be displayed in red. Clicking on the tab displays all duplicated sessions.

![Compliance table with no filters applied on the data](./resources/AV_Compliance_no_filter_highlight.png)

The Compliance table contains the following columns:

- id: the session ID
- night: the night of the session. Nights are defined as ranging from 12pm to 12pm on the next day
  - The 4th March 2025 at 12:30 will be classed as "night of the 2025-03-04"
  - The 5th March 2025 at 11:50 will be classed as "night of the 2025-03-04"
- start_time: the starting time of the sessions
- end_time: the end time of the session
- session_duration_h: the duration of the session, in hours
- time_in_bed_h: the time spent in bed during the session, in hours

The Compliance table can be downloaded in .csv format by clicking on the "Download" button under the table.

The Compliance table will be automatically updated when filters are applied. Once all duplicates have been removed, the tab title will no longer be red, and the table will be replaced by the mention "There are no duplicate sessions on the same night".

![Compliance tab with no duplicate sessions](./resources/AV_Compliance_ok.png)

Note that the compliance table is for information only. The presence of duplicate sessions will not prevent figure generation or data export.
