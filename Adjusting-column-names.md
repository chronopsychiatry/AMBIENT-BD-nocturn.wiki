When importing data in nocturn (through the app or through the package functions), common column names will be detected and used; for example, `time_at_sleep_onset` or `time_in_bed`. If some of your data columns have names that are not automatically recognised, you can set them manually. See below for detailed instructions.

## nocturn app

Column names can be changed in the app after loading a csv file, using the "Set Column Names" buttons.

![nocturn Set Column Names button](./resources/Set_column_names_button.png)

This will open a menu with drop-down menus for each column name. Select appropriate column names from the list. Hover on the "i" for additional information.

![Set Column Names menu](./resources/Column_names_menu.png)

Once you have made changes, scroll down and click on "Save". Alternatively, click on "Cancel" to discard changes, or "Reset" to come back to the original values.

## nocturn functions

After importing session or epoch data with nocturn, current column names can be accessed with `get_colnames`. Fields that show `NULL` do not have a column name assigned.

```r
get_colnames(example_sessions)
```

List of column names used in nocturn functions:
| Column name | Description |
| ----------- | ----------- |
| id          | Unique ID for each session |
... to be updated

Column names can be set with `set_colnames`.

```r
sessions <- set_colnames(sessions, col_names = list(time_in_bed = "time_in_bed_hours", birth_year="date.of.birth"))
```

Once column names have been set, they will be used by all nocturn functions.

If you frequently work with a data type whose column names are not automatically recognised by nocturn, please [open an issue](https://github.com/chronopsychiatry/AMBIENT-BD-nocturn/issues) to request them being added to pre-sets.
