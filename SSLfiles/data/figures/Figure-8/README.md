### Figure data and generation

This figure includes the following types of data:

- **Exact energies vs β (ED):** Energy levels as a function of inverse temperature β, obtained via exact diagonalization and stored in the `ED_Energies_vs_Beta` folder.
- **PDMS data:** Results from projected density matrix sampling, shown as markers at selected values of β; these data are defined directly within the plotting script.

The folder `ED_Energies`, which would contain the full exact energy spectrum and eigenvectors, is not included due to its large storage requirements. For a 4×4 lattice, the Hilbert space dimension is \(2^{16}=65{,}536\); storing all eigenvalues and eigenvectors as 64-bit numbers requires approximately 34 GB of storage, which is impractical for inclusion in a Git repository. The source code used to generate the exact diagonalization data is provided under `src/Exact_Diagonalization`.

The notebook `code-fig-8.ipynb` loads the available exact diagonalization data and combines them with the embedded PDMS data to generate the figure.
