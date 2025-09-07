# Non-Maxwellian Fluid Theory Based Plasma Simulation

Fusion and astrophysical plasmas are commonly simulated using kinetic codes such as PIC and grid-based Vlasov, or fluid codes such as MHD. Kinetic codes are able to well-represent the non-Maxwellian distribution function (NMDF) typical of many plasmas, but are computationally expensive. Fluid codes are much more computationally tractable, but are unable to correctly represent the NMDF. Izacard2017 describes an approach to analytically represent a more accurate NMDF in a fluid model. This work aims to create 1-D fluid code using the Izacard model, and parallelize it to run on a GPU.

## Simulation methods

* Spatial domain is represented with cells.
* Each cell contains a velocity distribution function (VDF) calculated using the algorithm from Izacard2016, outlined below:
  * The VDF is represented by a set of fluid hidden variables: density, velocity, temperature, kinetic flux, central flow, width of heat spread.
  * The fluid moments are calculated from a polynomial relationship to the hidden variables.
  * Spatial derivatives of the fluid moments (dM/dx) and the hidden variables (du/dx) are computed using a finite difference method
  * Matrix B, relating the dM/dx to du/dx is computed using standard linear algebra techniques.
  * Matrix B is then inverted using either eigendecomposition or Gaussian elimination.
  * Matrix B^-1 can then be used to calculate du/dt from dM/dt.
  * The hidden variables are then updated by solving the PDE of du/dt.
* This fluid code will be parallelized using spatial decomposition, where groups of spatial cells are simulated in parallel on a GPU. The code will be written in C++ using the Kokkos parallelization framework.

## Expected results

* The fluid simulation can be benchmarked with other codes (PIC, grid-based Vlasov) for accuracy in standard plasma test-cases such as Landau damping, two-stream instability, and Buneman instability. The fluid simulation is expected to have lower runtime and memory requirements than the kinetic codes.

## References

Izacard, Olivier. "Generalized fluid theory including non-Maxwellian kinetic effects." Journal of Plasma Physics 83.2 (2017): 595830201.
