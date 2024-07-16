Adding additional functionality to GRBoondi is a fairly straightforward operation. Simply create your code and save the code in your examples root directory. For example, lets say you create a new simulation in `Examples/MyNewSim` and design a new diagnostic variable called `MyNewDiag.hpp`. This file should be stored as `Examples/MyNewSim/MyNewDiag.hpp`. It is always best practice to never modify anything in the `Source` directory unless you are developing for GRBoondi itself! While the spirit of open source software is that you can see and do whatever you want to the source code, you should always try to separate your development from the development of GRBoondi itself.

## New Diagnostics

Creating new diagnostics is a simple procedure. As an example, we will describe adding a new diagnostic using the [ProcaSquared.hpp](https://github.com/ShaunFell/GRBoondi/blob/main/Source/Diagnostics/ProcaSquared.hpp) file.

Normally, members of a class won't be public, so we usually keep them in the `protected` access sector. The first member is the spatial resolution
```
const double m_dx;
```
We need this in order to compute physical coordinates of grid cells, which we will use to compute the background variables. We also need to define the center of the grid, which could either be user-defined or automatically computed.
```
const std::array<double, CH_SPACEDIM> m_center;
```
Finally, since we need the metric variables, we need an instance of the background class.
```
const background_t m_background;
```
We also need instances of the metric and matter variables themselves, where their values will be stored. The metric variables are computed using the background class and the matter variables will be pulled from the grid itself.
```
    template <class data_t> using MetricVars = ADMFixedBGVars::Vars<data_t>;
    template <class data_t> using MatterVars = ADMProcaVars::MatterVars<data_t>;
```
