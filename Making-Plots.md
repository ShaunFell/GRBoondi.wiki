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


# Plot Parameters: A Complete Guide
A list of all the plot parameters and a brief explanation are listed here. They are broadly separated into two classes: The Integral parameters and the 2D/3D parameters. Since the 2D and 3D plot routines use visit, they share many of the same parameters.

## Integral Plot Parameters
- `Header`
    - `data_path`
        - absolute or relative path to the directory containing the integrals data
    - `data_filename`
        - Name of the integrals output file, e.g. 'Integrals.dat'
    - `verbosity`
        - verbosity flag specifying how much information should be printed to the terminal. Possible values: 0 and 1
- `VariableData`
    - `plot_variables`
        - A space-separated list of all variables to be plotted. Must exist in the header lines of the integrals.dat file
    - `one_plot`
        - Flag specifying whether the plots of all the plot variables should be consolidated into a single image, e.g. the 'combined.png' image shown above.
    - `linestyles`
        - a space-separated list of various linestyles to use for each plot variable. Can either be empty or a list of characters whose length matches the length of `plot_variables`. The possible characters are elucidated [here](https://matplotlib.org/stable/gallery/lines_bars_and_markers/linestyles.html). 
- `PlotConfig`
    - `xscaling`
        - The type of scaling for the x-axis. Can either be 'linear' or 'log'
    - `yscaling`
        - The type of scaling for the y-axis. Can either be 'linear' or 'log'
    - `plotstyle`
        - The overall style for the plot images. See [this url](https://matplotlib.org/stable/gallery/style_sheets/style_sheets_reference.html) for the possible choices.
    - `set_xlim`
        - Flag specifying whether the x-axis should be truncated or not.
    - `xlim`
        - A space-separated list of two values specifying the lower and upper bounds for the x-axis, respectively.
    - `xlabel`
        - The label to be printed below the x-axis
- `Output`
    - `fileform`
        - The file format to be used when saving the image, e.g. '.png', '.svg', etc. 
    - `dpi`
        - The resolution of the images in dots-per-inch
    - `output_plot_path`
        - The absolute or relative path to the directory in which the plots will be saved. Directory must exist!


## 2D and 3D Plot Parameters
- `Header`
    - `hdf5_path`
        - 
    - `plot_header`
        -
    - `verbosity`
        -
    - `plot_type`
        -
- `EngineConfig`


- `VariableData`


- `AnnotationConfig`


- `PlotConfig`


- `Output`


### 3D Specific Parameters

- `PlotConfig`


- `ViewConfig`


### 2D Specific Parameters

- `SliceConfig`


- `MeshConfig`





