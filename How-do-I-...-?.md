## debug Shiny apps?
If you're getting a generic "ERROR: An error has occurred. Check your logs or contact the app author for clarification." message, you can get a more detailed message by using `options(shiny.sanitize.errors = FALSE)` at the top of your code. The snippet `options(shiny.fullstacktrace = TRUE)` may also be useful. Other tips are available [here](https://shiny.rstudio.com/articles/debugging.html), though because RStudio is not involved, much of the information does not apply.

We will soon expose the shiny server and application-level logs, which may provide additional insight.

## install R packages?

Packages should be automatically installed to a `R-pkgs` directory the first time they are loaded, if they aren't already installed. No special `install.packages` required.

If you find that packages aren't being installed automatically (1) [let us know](mailto:support@crunch.io) and (2) you can install the missing packages via an R notebook, which shares the same `R-pkgs` directory.


## force the Crunchy app to reload?

The crunchy app will reload automatically if one of its files changes. If you wish to reload an application without making code changes, use a whitespace or comment change to an R file.

http://docs.rstudio.com/shiny-server/#restarting-an-application discusses this further and seems to suggest that the process won't restart until all active sessions have ended.

## force the Crunchy app to refresh its cached data?
TBA
