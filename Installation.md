nocturn can be used in three different ways:

- Online
- Running as a shiny app locally
- As an R package, to use functions in your own scripts

## Online

In your web-browser, open [nocturn](https://nocturn.bio.ed.ac.uk).

## As a local Shiny app or R package

This allows to run the app on your local machine. Once installed, you will not need a network connection to run it.

Updates must be done manually by repeating this installation process.

1. Install the nocturn package from CRAN

```r
install.packages("nocturn", dependencies = TRUE, force = TRUE)
```

2. Load the library

```r
library(nocturn)
```

3. Start the application (will open in a web browser window)

```r
nocturn()
```

4. Alternatively, nocturn functions can be used in R scripts after the library has been loaded. See the [Example script](Example_script).
