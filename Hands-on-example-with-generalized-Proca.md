The theory we want to study in this example is a non-linear Proca theory of the form $$L_2 = - \frac{1}{4} F^{\mu \nu}F_{\mu \nu} - \frac{\mu^2}{2} \alpha_2 \left(A^{\mu} A_{\mu} + 2 \lambda \left(A^{\mu}A_{\mu}\right)^2 \right)$$

The additional interaction term modifies the dynamics in a substantial way.

#New Proca Class

The modifications to the dynamics enters via the `ProcaField` class. The first addition is new parameters. Here, we have a mass $\mu$, a non-linear coupling $\lambda$, and a generalized Proca coefficient $\alpha$. We will also introduce constraint-violation damping fields and so will need damping coefficients. The `ProcaField` class signature is
```
class ProcaField : public BaseProcaField<KerrSchild, ProcaField>
```
and the parameter struct is then
```
struct params_t
    {
        double mass;
        double alpha2;
        double vector_damping;
        double self_interaction;
    };
```
Notice, since we are evolving the field in the Kerr background, we use GRBoondi's inbuilt `KerrSchild` class, which defines a Kerr spacetime in Kerr-Schild coordinates.

GRBoondi comes equipped with prebuilt generalized Proca $L_2$ modifications. That means GRBoondi comes ready to evolve any lagrangian of the form $L = - \frac{1}{4} F^{\mu \nu}F_{\mu \nu} + \alpha_2 G_2(A^{\mu}A_{\mu})$, where $G_2$ is an arbitrary function of the Proca norm. Note that this is a *reduced* form of the generalized Proca $L_2$ lagrangian, since generically $G_2$ can be a function of the Proca field, the field strength, and the field strength dual.

To use the prebuilt $L_2$ modified evolution equations, we simply type-alias the `L2` class. Notice the `L2` class is templated over a generic definition of the $G_2$ function. 
```
using L2_t = L2<NonlinearG2>;
```
where we have defined `NonlinearG2` [explicitly](https://github.com/ShaunFell/GRBoondi/blob/4e38914a435aa9b179a9f6261231609f8fb49283/Examples/NonLinearProcaKerrBH/NonlinearG2.hpp). An $G_2$ function thats slotted into the `L2` templated argument must contain a function called `compute_function` which computes the value of $G_2(A^{\mu}A_{\mu})$, $\frac{ \partial G_2(X)}{\partial X}$, and $\frac{ \partial^2 G_2(X)}{\partial X^2}$. See the `compute_function` [definition](https://github.com/ShaunFell/GRBoondi/blob/4e38914a435aa9b179a9f6261231609f8fb49283/Examples/NonLinearProcaKerrBH/NonlinearG2.hpp#L32) for the implementation of $G_2$ in this example. 