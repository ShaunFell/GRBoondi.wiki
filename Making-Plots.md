The visualization tools shipped with GRBoondi heavily rely on python and the massively parallel [visit](https://visit-dav.github.io/visit-website/about/) utility. You should definitely use python 3 for all these scripts. If you would like to create movies, you will also need ffmpeg.

The visit version used to build these tools is 3.3.3 and the python version was 3.9.1. It's therefore recommended you use at least these versions.

The ffmpeg version used is 5.1.3, so any later version should work fine. 

If you have any problems using versions later than these listed version, I ask you reach out to me to figure out what the issue is.

See [[Visualization|Visualization]] for the specific usage of the plotting tools.

# Installation

You can install all the python packages using `pip`.
```
python -m pip install "matplotlib>=3.9.1" "numpy>=2.0.0" "pandas>=2.2.2"
```

Besides python and its packages, the only extra program you will need to install is `visit`. You can grab the latest version from [here](https://visit-dav.github.io/visit-website/releases-as-tables/). Follow the [visit installation guide](https://visit-sphinx-github-user-manual.readthedocs.io/en/develop/getting_started/Installing_VisIt.html) to install visit in your home directory, unless your cluster already supports it.