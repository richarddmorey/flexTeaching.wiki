*This content is relevant to flexTeaching version 0.2+.*

## 1. Install the latest version

```
# Install the devtools package first, if necessary
devtools::install_github("richarddmorey/flexTeaching", ref='ver2_combine', dependencies = TRUE)
```

## 2. Install the required packages for the demo assignments

This will be unnecessary in the future, once we have a better way of managing assignment dependencies.

```
# Install renv first, if necessary
pkgs = unique(renv::dependencies(system.file("assignments", package="flexTeaching"))$Package)
pkgs = pkgs[ !(pkgs %in% rownames(installed.packages())) ]

install.packages(pkgs, dependencies = TRUE)
```

## 3. Launch the demo

```
flexTeaching::launchApp()
```
