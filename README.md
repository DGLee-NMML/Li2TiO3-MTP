# Training Dataset and MTP Model for Li₂TiO₃

This repository contains the training dataset and the trained moment tensor potential (MTP) developed in this study for Li₂TiO₃.

## Contents

### 1. `training_set.cfg`

**Format:** MLIP configuration format (`.cfg`)

**Description:**
The dataset used for training the MTP. The dataset contains atomic configurations obtained from density functional theory (DFT) calculations.

Each configuration includes:

* atomic positions
* total energy
* atomic forces
* stress tensor

The dataset corresponds to the final training dataset used in the study.

### 2. `mtp_model.mtp`

**Format:** MLIP-2 model file

**Description:**
The trained MTP model. This file can be directly used for atomistic simulations, including geometry optimization and molecular dynamics, through the MLIP-2 interface.

### 3. `README.md`

**Description:**
This file. It describes the repository contents, file formats, software requirements, and basic usage of the dataset and trained model.

## Software Requirements

The MTP model is compatible with the MLIP-2 package and can be used with LAMMPS through the MLIP interface.

* MLIP-2 project: https://gitlab.com/ashapeev/mlip-2
* LAMMPS: https://www.lammps.org/

## Usage

To use the trained model in LAMMPS, the MLIP interface must be enabled.

A typical LAMMPS pair-style setup is:

```lammps
pair_style mlip mlip.ini
pair_coeff * * mtp_model.mtp Li Ti O
```

Example input scripts and detailed instructions are available in the MLIP-2 repository.

## Notes

* Units follow those used in the MLIP package: eV, Å, and eV/Å.
* The dataset is provided to facilitate reproducibility and further development of machine-learning interatomic potentials for defect-containing materials.
* Users should ensure that the element order in the LAMMPS input is consistent with the trained model and the simulated structure.

## Citation

If you use this dataset or model, please cite the associated publication:

[Full citation to be added after publication]

## License

The training dataset and trained MTP model are licensed under the Creative Commons Attribution 4.0 International License (CC BY 4.0).

Users are free to share and adapt the material for any purpose, provided that appropriate credit is given.

See the `LICENSE` file for details.
