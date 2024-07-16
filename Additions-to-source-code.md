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

Next is the public access sector. Of course, our class constructor is here. The function signature can be whatever you want. In this example, it's
```
ProcaSquared(double a_dx, const std::array<double, CH_SPACEDIM> a_center,
                 const background_t a_background)
        : m_dx(a_dx), m_center{a_center}, m_background{a_background} {};
```
We pass the spatial resolution, which is a member of the AMR class. Then the center of the grid, which is a member of the ProcaSimulationParameter. Finally, an instance of the background class.

Finally, the last member of the `ProcaSquared` class is the `compute` method. This method must *always* be present in every diagnostic class. This is the method that will be called to compute the quantities at each grid point. The method's signature must be
```
template <class data_t> void compute(Cell<data_t> current_cell) const
```
The argument is an instance of the `Cell` class, which represents each cell of the grid.

You can compute whatever you want in this method. Here, we compute the norm of the Proca field. Since we need the metric variables, we compute the grid cells coordinates and pass them to the background instance
```
Coordinates<data_t> coords(current_cell, m_dx, m_center);

// compute background variables
MetricVars<data_t> metric_vars;
m_background.compute_metric_background(metric_vars, coords);
```

Since the matter variables are computed on the grid, we pull the data from the current cell as
```
const auto matter_vars = current_cell.template load_vars<MatterVars>();
```

Finally, we use some of the utilities of the `TensorAlgebra` namespace to compute the inverse of the spatial metric.
```
const auto gamma_UU{TensorAlgebra::compute_inverse_sym(metric_vars.gamma)};
```

With all the pieces, we can now compute the norm of the Proca field.
```
data_t Asquared;
Asquared = -matter_vars.phi * matter_vars.phi;
FOR2(i, j)
{
   Asquared += gamma_UU[i][j] * matter_vars.Avec[i] * matter_vars.Avec[j];
};
```
We first define a scalar whose datatype is the templated datatype (which could be a double or a SIMD object). We then compute each term of the Proca norm. The `FOR2` is a preprocessor definition which stands for `for (int i{0}; i<3; i++){ for (int j{0}; j<3; j++){` and automatically takes the spatial dimension in to account. There are also [preprocessor definitions](https://github.com/GRTLCollaboration/GRChombo/blob/main/Source/utils/DimensionDefinitions.hpp) for `FOR1`, `FOR3`, `FOR4`, and `FOR5`.