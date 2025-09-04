# Cycling Level of Stress Map

Displays a map showing levels of traffic stress for cycling.  The data included with this project is currently only a very small subset for example purposes. To generate larger maps, use the [ltsanalyzer](https://github.com/rcmc2020/ltsanalyzer).


## Quick Start
1. Generate a stressmodel using the [stressmodel](https://github.com/BikeOttawa/stressmodel) tool and place the resulting files in `app/data` with the `level_` prefix, i.e. `level_1.json`
2. Serve the site though a local web server so it does not produce CORS errors:

    ```
    $ python3 -m http.server 8000
    ```