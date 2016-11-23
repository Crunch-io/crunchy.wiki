Here's how you deploy your Crunchy app on shiny.crunch.io:

* Go to https://app.crunch.io/, log in, and click "Notebooks". If you don't have access to the Notebooks feature, email support@crunch.io to enable it.
* Once the notebook server loads, if you don't already have a folder called "shiny-apps", make one. The Notebook UI is a little clunky; to do this, click "New" at top right and select "Folder", and it creates "Untitled folder". Then check the checkbox next to the new folder, click "Rename" above the list, and rename it.
* Inside of the shiny-apps dir, you'll create a directory for each app.
* Inside that app directory, upload your shiny ui.R and server.R files.
* Access your new shiny app at https://shiny.crunch.io/user/{userid}/{app_dir}/. Your userid is what you see in the notebook server URL, but don't worry that it has a userid in the URL: the app is public, and anyone who has access to the dataset(s) you specify in the R code will be able to query the data through your app.

You can share that URL, or you can set it as a "dashboard" to appear in the Crunch app when someone loads the dataset there. To do that, contact support@crunch.io.