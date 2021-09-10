# This is a level 1 header.

This is a new page.  We are testing the wiki writing tools.
## Background of the FLOSIC software
The FLOSIC code is based on the UTEP version of NRLMOL, the Naval Research Laboratory Molecular Orbital
Library.[1-4] NRLMOL is a massively parallel code for electronic structure calculations on molecules and clusters.
It is based on the Kohn-Sham (KS) formulation of density functional theory (DFT) and solves KS equations by
expressing the KS orbitals as a linear combination of Gaussian orbitals. NRLMOL was developed by Mark Pederson
and collaborators.
The FLOSIC code contains an implementation of the Fermi-Löwdin orbital self-interaction correction (FLO-SIC)
method[5-8] that corrects the self-interaction error for common exchange-correlation functionals. In FLO-SIC, the
Kohn-Sham canonical orbitals are transformed into Fermi orbitals, which are orthogonalized to become Fermi-Löwdin
orbitals (FLOs). These FLOs are used to evaluate the orbital-dependent self-interaction corrected total energy. The
transformation requires a set of parameters that are points in three dimensional space, the so-called Fermi-orbital
descriptors (FODs). These FODs form what can be thought of as the electronic geometry. The FOD positions are
optimized to minimize the total energy. Thus, there are two geometries to consider in a FLO-SIC calculation: The
molecular geometry (given by the atoms) and the electronic geometry (given by the FODs).
The optimization of the FODs is a critical part of a FLO-SIC calculation. FOD optimization is analagous to a molecular
geometry optimization. From a given FOD starting point, FOD forces (energy gradients with respect to FOD positions)
are calculated and fed into a gradient-based optimization scheme, along with the FOD positions and the total energy,
to update FOD positions. The optimization continues until the total energy and the FOD forces are converged.

The following is a list of some SIC-related properties that are calculated using the FLOSIC code:
*  Total energy
* SIC contribution to the energy
* Orbital energies
* Orbital contributions to the self-interaction correction: self-Coulomb, self-exchange, and self-correlation energies.
* Analytical FOD forces (for FOD optimization using conjugate gradient or LBFGS optimizers)
* Orbitals in .cube format