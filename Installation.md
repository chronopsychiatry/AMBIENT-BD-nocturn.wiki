## Interactive interface
The Ambient Viewer app is currently under development. You can however run it locally by following these steps:

1. Clone the Ambient Viewer repository
```
git clone 
```

2. In R, from the cloned repository, load the shiny library and start the app
``` r
setwd("AmbientViewer")  # Replace with the path to the cloned repository
library(shiny)
runApp("app")
```

## Command line interface
AmbientViewer functions can be used in R to manipulate sessions and epochs data and generate the same plots as in the interactive version.

It can be installed using `pak`:

``` r
install.packages("pak")
pak::pkg_install("chronopsychiatry/AmbientViewer")
```
