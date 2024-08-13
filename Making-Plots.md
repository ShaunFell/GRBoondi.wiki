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

# Examples and Software Testing

GRBoondi contains a plethora of test routines to verify the correctness of the software. One of these routines includes test functions for the Post-Processing modules, located in GRBoondi/Tests/PostProcessing_test. Executing the command `./runtests` executes the test suite and populates several output directories. For example, in the GRBoondi/Tests/PostProcessing_test/2d_plots directory, there are several 2D plots of the Lorentz norm of the Proca field, $A_{\mu}A^{\mu}$, around a Kerr black hole. This data was produced from the [ProcaKerrBH](https://github.com/ShaunFell/GRBoondi/tree/main/Examples/ProcaKerrBH) example. The Asquared0000.png file is shown below:
![image](https://github.com/user-attachments/assets/6aa14509-f85b-41b1-9cc1-c5fc928707b2)

A movie generated from the post-processing routines is also created from the series of images in the 2d_plots/ directory. The movie is shown below. As it is only a test program to verify the functionality of the post-processing routines, the movie is fairly short.

https://github.com/user-attachments/assets/b5d13adf-1b7b-4689-b073-32fb8a4fc322

The combined plot generated from the integral plotter (IntegralsPlot.py) is shown below:
![combined](https://github.com/user-attachments/assets/d65c3e44-b86f-4e7c-b265-f9a9c54b0f67)

An example of a 3D movie is shown here:

https://github.com/user-attachments/assets/262559bf-4cab-4ef4-b763-e8c2c6e87132


All the parameter files used in creating these plots are located in GRBoondi/Test/PostProcessing_test/ with self-explanatory filenames.









