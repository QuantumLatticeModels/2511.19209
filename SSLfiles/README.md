# Projected Density Matrix Sampling for Lattice Hamiltonians

This repository contains the code and minimal example data supporting the paper:

> A. Karna, H. S. Wu, S. Chandrasekharan, R. K. Kaul  
> *“Projected Density Matrix Sampling for Lattice Hamiltonians”*  
> arXiv:2511.19209v2  
> https://doi.org/10.48550/arXiv.2511.19209  
> Submitted to Physical Review D (under review).

The implementation shows a continuous-time Monte Carlo algorithm for sampling projected thermal density matrices and computing low-lying spectra of quantum lattice Hamiltonians without Trotter discretization errors.

## Repository structure

The `src` directory contains the core implementation of the algorithm and other important data generation scripts via Exact Diagonalization.  
The `data` directory includes small reference datasets and figure-generation scripts; large raw data are not stored in the repository.

## Reproducibility

All numerical results reported in the paper can be reproduced using the provided examples together with the documented simulation parameters and environment specifications.

## Reference

If you use this code, please cite:

> *A. Karna, H. Wu, S. Chandrasekharan, R. Kaul, “Projected Density Matrix Sampling for Lattice Hamiltonians,”*  
> *arXiv:2511.19209v2, https://doi.org/10.48550/arXiv.2511.19209*

## Notes

This repository is intended for research and reproducibility purposes. Please consult the paper for methodological details.
