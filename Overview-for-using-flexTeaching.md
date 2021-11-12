*This content is relevant to flexTeaching version 0.2.*

The following material assumes you are familar with [R](https://www.r-project.org/) and [RStudio](https://www.rstudio.com/products/rstudio/download/), and have recent versions of both installed.

You'll need to install the following packages in R:

```
install.packages(c('devtools','rsconnect'))
```


# Preliminaries

Your flexTeaching assignments will be stored in a private repository on [github](https://github.com/), edited with Rstudio, and installed to [shinyapps.io](https://www.shinyapps.io/). The following guide will get you up and running with a "default" installation of flexTeaching.

Here's the basic outline of the workflow:
* Create a private copy of flexTeaching on github.
* Fork the private copy to your local computer.
* Edit the assignments.
* Push the edited package back to the github private repository.
* Install the package to your local computer from github.
* Deploy the app to shinyapps.io.

The following covers all aspects of the above in detail.


## 1. Create a github account

flexTeaching is an R package that will be installed from github and then deployed to the server. A github account will be used to store your flexTeaching assignments and to log into [shinyapps.io](https://www.shinyapps.io/). 

You should also enable [two-factor authentication](https://docs.github.com/en/github/authenticating-to-github/securing-your-account-with-two-factor-authentication-2fa/configuring-two-factor-authentication) for security reasons.

## 2. Create a github "private access token"

Your flexTeaching package, with your assignments, needs to be stored in a *private* github repository; otherwise, anyone will be able to see the "master secret". In order to access your private repositories from within R, you'll need to create a private access token (PAT). A PAT will enable you to install packages from private github repositories.

1. Log into github
2. Generate a token at https://github.com/settings/tokens. Copy the token
3. Create and open an `.Renviron` file in your home directory (if you're not sure how, try [here](https://www.roelpeters.be/what-is-the-renviron-file/)), or open the existing one.
4. Add a new line that says:
```
GITHUB_PAT=YOUR_GITHUB_PAT
```
(of course, replacing `YOUR_GITHUB_PAT` with the PAT you generated in step 2. Save the .Renviron file. 

5. Start R, and type `Sys.getenv()['GITHUB_PAT']`. You should see your PAT token if the edits to `.Renviron` have taken.

## 3. [Create a private repository](https://docs.github.com/en/get-started/quickstart/create-a-repo) on github.

You can call it whatever you like. We'll refer to it here as `yourusername/privateFlexAssignments`.

## 4. Install the latest flexTeaching

```
devtools::install_github('richarddmorey/flexTeaching')
```

## 5. Create a new fork of your private repository on your local computer.

## 6. Grab the latest version of `flexTeaching_assignments` as a zip file.

1. https://github.com/richarddmorey/flexTeaching_assignments/
2. Click "Code"
3. Click "Download as zip"

## 7. Unzip into the local folder containing your private repository.

This will create a new copy of the demo flexTeaching assignments.

It is at this point that you would edit the assignments, but for the purposes of this tutorial we'll just keep the default assignments.

## 8. Push your local copy of the flexTeaching assignments to your private repository on github

## 9. Install your private version of the flexTeaching demo assignments with the `devtools` package

```
devtools::install_github(`yourusername/privateFlexAssignments`, dependencies = TRUE)
```

## 10. Test the assignments

```
flexTeaching::pkg_options(assignment_pkg = 'FTassignments')
flexTeaching::launchApp()
```


# Using shinyapps.io

You can also push to a shiny server like `shinyapps.io`

## 1. Configure shinyapps.io

We'll put our copy of flexTeaching with the assignments on `shinyapps.io`, but first we need to configure it.

1. Log into [shinyapps.io] with your github credentials.
2. Go to the Dashboard
3. Under "Account/Profile/GitHub Authentication" enable "Private repository access"
4. Under "Tokens" click "Add a token"
5. Click "Show token", then "Copy to clipboard"
6. Paste the R code into R. this will enable you to deploy apps.
7. Add your GitHub PAT token.

## 2. Grab a copy of flexTeaching

1. https://github.com/richarddmorey/flexTeaching
2. Click "Code"
3. Click "Download as zip"
4. Unzip 
5. Open the project
6. Open 'inst/app/.Rprofile'
7. Add the line 

## 3. Create a private copy of the flexTeaching repository

## 4. Edit the master seed in `inst/app/secret`

## 5. Edit the option `assignment_pkg` to match your assignments package name

In `R/pkg_options.R`

## 6. Open `inst/app/children/setup.Rmd`

Change options here, load your own package library

## 7. Push all changes back to GitHub

## 8. Install both your secret packages from GitHub

Using `devtools`

## 9. Deploy `inst/app/app.Rmd` and all support files in that folder to `shinyapps.io`

In R, in your local `flexTeaching` project, run

```

library(dplyr)

# Create list of files to deploy, while skipping unnecessary files
here::here('inst/app/') %>% 
  dir(all.files = TRUE, recursive = TRUE, full.names = FALSE) %>%
  data.frame(dir = .) %>%
  filter(!grepl(x = dir, pattern = 'rsconnect|cache')) %>%
  pull(dir) -> manifest

rsconnect::deployApp(
  appName = 'privateFlexTeach', # For example
  appFiles = manifest,
  appDir = here::here('inst/app/'),
  appPrimaryDoc = 'app.Rmd',
  forceUpdate = TRUE,  
  logLevel = 'verbose'
  )
```





