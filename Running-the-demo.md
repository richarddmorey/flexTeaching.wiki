*This content is relevant to flexTeaching version 0.2+.*

## 1. Install the latest version

```
# Install the devtools package first, if necessary
# Then, install the main package
devtools::install_github('richarddmorey/flexTeaching')
# Install the example assignments package
devtools::install_github('richarddmorey/flexTeaching_assignments')
# The above line installs a package called 'FTassignments' with all the demos
```

## 2. Set `flexTeaching` to use the demo assignments

```
flexTeaching::pkg_options(assignment_pkg = 'FTassignments')
```

## 3. Launch the demo

```
flexTeaching::launchApp()
```
