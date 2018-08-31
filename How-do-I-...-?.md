## debug Shiny apps?
If you're getting a generic "ERROR: An error has occurred. Check your logs or contact the app author for clarification." message, you can get a more detailed message by using `options(shiny.sanitize.errors = FALSE)` at the top of your code. The snippet `options(shiny.fullstacktrace = TRUE)` may also be useful. Other tips are available [here](https://shiny.rstudio.com/articles/debugging.html), though because RStudio is not involved, much of the information does not apply.

An alternative to changing the error messaging in the app is to check the application logs. At jupyter.crunch.io, there is a "shiny-logs" directory at the same level as your "shiny-apps" directory. Check the file timestamps to find the log file that most likely has the error you're looking for (if you're debugging live, it's the one that was updated seconds ago).

## install R packages?

Packages should be automatically installed to a `R-pkgs` directory the first time they are loaded, if they aren't already installed. No special `install.packages` required.

If you find that packages aren't being installed automatically (1) [let us know](mailto:support@crunch.io) and (2) you can install the missing packages via an R notebook, which shares the same `R-pkgs` directory. 

One known reason that packages fail to install automatically is if they take a long time, whether because they have lots of dependencies (other packages that need to be installed) or require compilation ('dplyr' is an example of both). The shiny server websocket has a short timeout, so if the package installation is too slow, the process will get killed in the middle of installation. This will leave an incomplete package install in the `R-pkgs` directory and possibly also a `00LOCK` directory there too. Both will need to be deleted before attempting to install again. If this happens, install the missing packages in an R notebook--it doesn't suffer from the same short timeout constraint.

## force the Crunchy app to reload?

The crunchy app will reload automatically if one of its files changes. If you wish to reload an application without making code changes, use a whitespace or comment change to an R file. However there can be a lag between when the edits are made and when the application actually restarts which can make debugging difficult. 

The best way to ensure that the application actually restarts is to add an empty file called `restart.txt` to the app directory. Whenever the timestamp on this file changes, either by using the `touch` utility or editing the file, the app will immediately reload. This is especially useful if you are installing packages, or changing data files associated with the app. 

http://docs.rstudio.com/shiny-server/#restarting-an-application discusses this further and seems to suggest that the process won't restart until all active sessions have ended.

## force the Crunchy app to refresh its cached data?
TBA
