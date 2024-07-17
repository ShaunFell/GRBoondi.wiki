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

GRBoondi comes equipped with prebuilt generalized Proca $L_2$ modifications. That means GRBoondi comes ready to evolve any lagrangian of the form $L = - \frac{1}{4} F^{\mu \nu}F_{\mu \nu} + G_2(A^{\mu}A_{\mu}) A^{\mu}A_{\mu}$