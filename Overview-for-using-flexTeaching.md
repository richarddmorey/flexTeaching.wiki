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

You can call it whatever you like. We'll refer to it here as `yourusername/privateFlex`.

## 4. Create a new fork of your private repository on your local computer.

## 5. Grab the latest version of flexTeaching as a zip file.

## 6. Unzip into the local folder containing your private repository.

This will create a new copy of flexTeaching.

It is at this point that you would edit the assignments, but for the purposes of this tutorial we'll just keep the default assignments.

## 7. Push your local copy of flexTeaching to your private repository on github

## 8. Install your private version of `flexTeaching` with the `devtools` package

```
devtools::install_github(`yourusername/privateFlex`, dependencies = TRUE)
```

## 9. Configure shinyapps.io

We'll put our copy of flexTeaching on `shinyapps.io`, but first we need to configure it.

1. Log into [shinyapps.io] with your github credentials.
2. Go to the Dashboard
3. Under "Account/Profile/GitHub Authentication" enable "Private repository access"
4. Under "Tokens" click "Add a token"
5. Click "Show token", then "Copy to clipboard"
6. Paste the R code into R, under your local `privateFlex` project. This will enable you to deploy apps.


## 10. Deploy `flexTeaching` to `shinyapps.io`

In R, in your local `flexTeaching` project, run

```
rsconnect::deployApp(
  appDir = here::here('inst/app/'),
  appPrimaryDoc = 'solve.Rmd',
  appName = 'privateFlex'
)
```





