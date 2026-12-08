# Exploring wave-optics effects on the stochastic gravitational-wave background

Code accompanying Jhon Jaramillo's master's thesis on the propagation of primordial gravitational waves through scalar cosmological inhomogeneities.

This repository brings together symbolic calculations in Mathematica and, as development continues, numerical simulations in Python.

## Mathematica notebook

[GW_Propagation_Documented.nb](mathematica/GW_Propagation_Documented.nb) constructs the perturbative hierarchy of the gravitational-wave propagation operator on a scalar-perturbed, spatially flat FLRW geometry, under the classical matter approximation.

The propagation equation is linear in the gravitational-wave amplitude. A separate parameter, epsilon, organizes the expansion of the geometry and wave field. The notebook constructs the zeroth-, first-, and second-order equations in epsilon, including their temporal and spatial projections in Poisson gauge. It derives differential equations and effective sources rather than evaluating Green-function integrals.

### Authorship

The Mathematica propagation code was developed jointly by **Jhon Jaramillo and Alice Garoffolo**, Jhon's co-supervisor, building on the propagation formalism of Garoffolo cited below. The notebook contains explanations of the geometry, conventions, and calculation.

### Requirements

- Wolfram Mathematica. The distributed notebook was saved with Wolfram 15.0.
- [xAct](http://www.xact.es/), including xTensor, xPert, and xPand, installed on the Wolfram Language search path.

The exact package versions loaded are reported in their startup messages. No compatibility claim is made for every Mathematica or xAct version.

### Running the calculation

1. Download or clone this repository.
2. Open `mathematica/GW_Propagation_Documented.nb` in Mathematica, rather than a plain-text editor.
3. Save any work in the current kernel before evaluating the reset cell: `Quit[]` terminates that kernel.
4. Execute the reset separately, then evaluate the remaining input cells in their displayed order.
5. Inspect the printed operators, source terms, and projected equations. Execution time depends on the system, especially at second order.

The notebook has been verified by the author. This repository setup does not constitute an independent scientific audit or an automated reproduction of that verification.

GitHub may display the notebook's source rather than its formatted mathematical contents. Open the `.nb` file in Mathematica to view the document as intended.

## Python simulations

Numerical simulations will be added as they are prepared for distribution. They will have their own execution instructions and dependency specifications; no Python installation is needed to use the current Mathematica notebook.

## References

- A. Garoffolo, *Wave-optics limit of the stochastic gravitational wave background*, [arXiv:2210.05718](https://arxiv.org/abs/2210.05718).
- C. Pitrou, X. Roy, and O. Umeh, *xPand: An algorithm for perturbing homogeneous cosmologies*, [arXiv:1302.6174](https://arxiv.org/abs/1302.6174).
- E. Gourgoulhon, *3+1 Formalism and Bases of Numerical Relativity*, [arXiv:gr-qc/0703035](https://arxiv.org/abs/gr-qc/0703035).

Please acknowledge the code authors and cite the relevant scientific and software references when discussing calculations based on this work.
