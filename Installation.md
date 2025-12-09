nocturn can be used in three different ways:

- Online
- Running as a shiny app locally
- As an R package, to use functions in your own scripts

## Online

In your web-browser, open [nocturn](https://shinyserver.bio.ed.ac.uk/app/07_nocturn_app).

The app is kept up-to-date with the latest github version.

## As a local Shiny app

This allows to run the app on your local machine. Once installed, you will not need a network connection to run it.

Updates must be done manually by repeating this installation process.

1. Install the nocturn package

```r
devtools::install_github("Chronopsychiatry/AMBIENT-BD-nocturn", dependencies = TRUE, force = TRUE)
```

2. Load the library

```r
library(nocturn)
```

3. Start the application (will open in a web browser window)

```r
nocturn()
```

4. Alternatively, nocturn functions can be used in R scripts after the library has been loaded. See the [Example script](Example_script) and [package manual](https://github.com/chronopsychiatry/AMBIENT-BD-nocturn/tree/main/Package_manuals).

## R package

Follow the steps to install the package as listed above. Once you have loaded the library, you will have access to nocturn R functions. A list of available functions is available in the [package manual](https://github.com/chronopsychiatry/AMBIENT-BD-nocturn/tree/main/Package_manuals) (choose the manual that corresponds to your version).

If you are not sure which version of nocturn you have installed, run (in R) `packageVersion("nocturn")`.

To update the package, run:

```r
devtools::install_github("Chronopsychiatry/AMBIENT-BD-nocturn", force = TRUE)
```

See also the [Example script](Example_script) for an example of how to use nocturn functions.
