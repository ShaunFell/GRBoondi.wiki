# Visualization

Since GRBoondi outputs the 3D data to HDF5 files, you can in theory use any visualization software you wish that has to capability to load HDF5 files. However, the most powerful one I've come across is [Visit](https://visit-dav.github.io/visit-website/index.html). Visit is a highly-scalable open source visualization toolkit that can handle **huge** simulation data. It also has the capability to parallelize its visualization engine using MPI processes.

Since the 3D data will most likely be stored on your clusters large data storage filesystem, and the 3D data is usually quit huge, its probably best to either use your clusters version of Visit, or download it to your home directory on the cluster, then execute the gui via command-line (e.g. execute `visit`). Alternatively, you can download Visit to your local machine and use visit's remote visualization functionality to create a connection to your cluster's data pool from within Visit.

Visit isn't a difficult piece of software to use, and due to its large versatility, it pays to get familiar with it. (See the [docs](https://visit-sphinx-github-user-manual.readthedocs.io/en/develop/using_visit/index.html)). Nonetheless, GRBoondi has postprocessing routines to simplify many of Visits procedures, located in GRBoondi/PostProcessing. 

## PostProcessing

Currently, there exists three plotting routines for data visualization, the first two leveraging Visit's extensive function list and the last using Matplotlib

The main source code for both the 2D and 3D plotting routines is in GRBoondi/PostProcessing/VisitPlot.py. The setup file `2DPlotParams.ini` contains the relevant configuration variables for the 2D plots and likewise 3DPlotParams.ini for the 3D plots. Most of the parameters are self-explanatory, however some require elucidation.

### 2D Slices

An example of the 2D plot parameters is in PostProcessing/2dPlotParams.ini. For 2D plots, the most important parameters are:

- `hdf5_path`
    - This is the absolutely directory name where the hdf5 files are stored
- `plot_header`
    - This is the filename prefix for the hdf5 plot files, which should match with `plot_prefix` in the simulation parameter file
- `plot_variables`
    - This is the list of variables you want to plot
    - This should be a subset of `plot_vars` in the simulation parameter file
    - It takes the form `plot_variables = var1 var2 var3 ...`
- `set_plot_bounds_<i>`
    - This is the flag specifying whether the i-th variables plot values should be clipped
- `plot_variables_range_<i>`
    - This is a list of 2 values specifying the lower and upper range of the i-th variables plot values
- `plot_u_min`, `plot_u_max`, `plot_v_min`, `plot_v_max`
    - These are floats specifying the boundaries of the plot axes, where `u` corresponds to the x-axis and `v` correspond to the y-axis
    - For example, setting `plot_u_min = 0 plot_u_max = 512 plot_v_min = 0 plot_v_max = 512`  will create a 2D plot where the x-axis and y-axis range from 0 to 512
- `make_movie`
    - This is a flag telling the script to create a movie of the create plots or not

You can then execute the script using
```
visit -nowin -cli -s VisitPlot.py PlotParams.ini
```

You can even tell visit to use more processes by adding the `-np` option. For example, to use 32 processes, add `-np 32`

The rest of the parameters are fairly self-explanatory. For example, the `userInfoFlag` specifies whether the VisIt user information should be printed on the plot image. The `colortable` parameter specifies what should the color scheme be for the plot. You're choices for this are

![Screenshot_20240812_210956](https://github.com/user-attachments/assets/a8a396f4-8862-410c-8122-696c1172be9f)



### 3D Plots

An example of the 3D parameters is in PostProcessing/3DPlotParams.ini. 3D plotting can take a lot longer to set up properly than 2D plotting, since there's now many more variables that need to be set, for example camera position, camera angle, opacity, etc. We elucidate some of the important variables below. Many of the parameters carry over from the 2D plotting routine, so we only explain the new important ones.

- `opacityMode`
    - This sets the type of opacity scaling for the plot. 
    - You probably want to choose `opacityMode = freeform` and set appropriate ramp boundaries (see below)
- `ramp_min` and `ramp_max`
    - This sets the behavior of the opacity as a function of the plot variable value.
    - This assumes the opacity is a linear function on the normalized range of plot values (e.g. on the range [0,1]). 
    - `ramp_min` sets the lower edge of the ramp, on the range [0,1]
    - `ramp_max` sets the upper edge of the ramp, on the range [0,1]
    - Every value below `ramp_min` is completely transparent, and everything above it opaque. 
    - These two parameters are tricky to get right and take some tinkering to obtain nice looking plots
- `useColorVarMin` and `useColorVarMax`
    - these are boolean flags telling the routine to place bounds on the values of the plot variables
- `colorVarMin` and `colorVarMax`
    - these are the crop boundaries for the plot variable values
    - These are only activated if `useColorVarMin` or `useColorVarMax` are activated, respectively.
- `useOpacityVarMin` and `useOpacityVarMax`
    -  Similar to `useColorVarMin` and `useColorVarMax`, these are boolean flags telling the plotting routine to place bounds on the opacity as a function of plot variable value.
- `opacityVarMin` and `opacityVarMax`
    - these places bounds on the plot variable values to be used for the opacity function.
- `renderertype`
    - The rendering algorithm to use
- `sampling`
    - the sampling algorithm to use
- `viewNormal`
    - the normal vector along which the camera looks
- `focus`
    - the point in the computational box that the camera looks at
    - You probably want to set this to the center of the simulation
- `viewUp`
    - The vector that specifies the up direction for the camera
- `viewAngle`
    - The viewing angle
    - Analogous with choosing a wide angle lens or a narrow one. 
- `parallelScale`
    - the distance along the `viewNormal` the camera is form the target.
    - a smaller value corresponds to moving the camera closer to the `focus` point
    - This is probably the value you should change to zoom in to a region
- `nearPlane` and `farPlane`
    - These planes are distances from the camera that determine the region that is in focus.
- `imageZoom`
    - the absolute zoom value of the camera. 
    - This doesnt change the position of the camera, but only zooms in.
    - if an axis label is along the path of the camera view normal, using this parameter to zoom in will also enlarge the axis label!
        - If you have labels in the way of the camera, you can use `parallelScale` to zoom in, which physically moves the camera along the viewing angle


**Extra tips**

Sometimes its difficult to find the right opacity values to make the plot look nice over the whole dataset. If your plot values are positive-definite over the whole data range, a small trick you can use is to place a really small lower bound on the data via `colorVarMin` and set the plot scaling to `plotscaling = log`. The lower bound should be a few orders of magnitude lower than the data you want to visualize. This pushes the plot variable data towards the upper end of the color set and makes most of the data visible.


### Parallel Engine

As mentioned, Visit has the capability to run its visualization engine using MPI processes, allowing for massive parallelization. The plot routines just mentioned also take advantage of this. In the plot parameter file, you can specify a handful of engine parameters, like launching the engine on a job scheduler, e.g. Slurm. This has the advantage of utilizing the massive computational power available in high performance computing clusters to generate plots from large datasets. 

The parallelization-specific parameters are under the header `[EngineConfig]`, which contains several options

- `host`
    - this is the host computer that will manage the parallel engine
- `use_parallel`
    - this is a boolean flag that tells the plot routine if you want to utilize a parallel engine or not. 
    - Default is 0
- `number_processes`
    - This is the number of MPI processes you want to allocate to the engine
    - This number shouldnt exceed the number of cores available to you
- `number_nodes`
    - This is the number of compute nodes
    - Check your clusters job queue's for your limits
- `partition`
    - This is the job queue name that the parallel engine will be submitted to
- `job_cmd`
    - This is the job submission command
    - For slurm, you can use `srun`, `sbatch`, etc.
    - For Torque/Maui, you can use `qsub`, etc.
- `time_limit`
    - This is the time limit for the submitted job
- `job_name`
    - the name of the job
- `additional_launch_args`
    - These are additional arguments that are passed to the job submission command
    - For example, if you want to restrict the processes to have 1 cpu each, adding `additional_sub_args = --cpus-per-task=1` is analogous to running `srun --cpus-per-task=1`
- `use_gpus` and `ngpus_per_node`
    - A flag to tell visit to use GPUs that are present on the compute node
    - Specify the number of gpus per node. Default is 1

### Line Plots

The third plotting routine featured in GRBoondi is a very simple lineout plotter called `IntegralsPlot.py`. It'll take the integral files output from GRBoondi and generates a line plot over time. This is very useful for quickly visualizing the various integral over time, including flux integrals.

There are only a handful of parameters for the line plotter. Besides the usual header parameters, there are also

- `VariableData`
    - `plot_variables`
        - a space-separated list of variables to be plotted from the .dat
    - `one_plot`
        - flag telling the post-processor to combine all variable plots into a single figure
    - `linestyles`
        - a space-separated list of line styles to use for each plot variable
- `PlotConfig`
    - `xscaling`
        - scaling of the x-axis ticks. Can be either 'linear' or 'log'
    - `yscaling`
        - scaling of the y-axis ticks. Can be either 'linear' or 'log'
    - `plotstyle`
        - overall style of the figure. For a list of possible styles, see https://matplotlib.org/stable/gallery/style_sheets/style_sheets_reference.html
    - `set_xlim`
        - Flag to specify the limits of the x-axis
    - `xlim`
        - if `set_xlim = 1`, this space-separated list specifies the lower and upper limit of the x-axis, respectively
    - `xlabel`
        - string specifying the label of the x-axis
- `Output`
    - `fileform`
        - format of the image the plot is saved to, 'png', 'svg', 'pdf', etc.
    - `dpi`
        - resolution of the image in dots per inch
    - `output_plot_path`
        - absolute or relative path of the directory the image should be saved to

You can then execute the script using
```
python IntegralsPlot.py IntegralsPlotParams.ini
```

This will create a pandas.DataFrame object from the `Integrals.dat` data and generate a time-series plot for each user-specified variable. If `one_plot` is set to `1`, then the plots are combined into a single shared-axis plot called `combined.<format>`, where `<format>` is the format of the image, e.g. '.png', '.svg', etc. The plots are stored in the path specified by `output_plot_path`.

## Dependencies
For generating line plots using your python3 version, you will need the following packages:
 * matplotlib >= 3.9.1
 * numpy >= 2.0.0
 * pandas >= 2.2.2