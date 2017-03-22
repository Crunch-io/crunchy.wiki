## Debug Shiny apps
If you're getting a generic "ERROR: An error has occurred. Check your logs or contact the app author for clarification." message, you can get a more detailed message by using `options(shiny.sanitize.errors = FALSE)` at the top of your code. The snippet `options(shiny.fullstacktrace = TRUE)` may also be useful. Other tips are available [here](https://shiny.rstudio.com/articles/debugging.html), though because R Studio is not involved, much of the information does not apply.

We are working on exposing the shiny server, and application level logs, but do not know when this will be available.

## install R package dependencies
Run your R configuration commands inside an R notebook on the Jupyter Notebook Server.

More info TBA.

## force the Crunchy app to reload
The crunchy app will reload automatically if one of its files changes. If you wish to reload an application without making code changes, use a whitespace or comment change.

## force the Crunchy app to refresh its cached data
TBA
