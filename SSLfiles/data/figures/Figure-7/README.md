### Figure data and generation

This figure includes three distinct types of data:

- **Exact energies (ED):** Energy levels obtained via exact diagonalization of the Hamiltonian, stored in the `ED_Energies` folder.
- **Exact energies vs β (ED):** Energy levels as a function of inverse temperature β, obtained via exact diagonalization and stored in the `ED_Energies_vs_Beta` folder.
- **PDMS data:** Results from projected density matrix sampling, shown as markers at selected values of β; these data are defined directly within the plotting script.

The notebook `code-fig-7.ipynb` loads the exact diagonalization data from the folders above and combines them with the embedded PDMS data to generate the figure.
