# Numerical Cross Sections
A repository to hold the cross sections generated in "Numerical Determination of the Gravitational Cross-Sections of an Accreting Binary"


![crosssections](./basins_theta.gif)

# Cross sections are held in the file:
## `cross_sections_two_body.csv`


This file contains the results of two-body scattering simulations, storing the numerically measured interaction cross sections and key system parameters.

---

### **File Format**

The data are stored as a comma-separated values (CSV) file with the following columns:

| Column | Symbol | Description |
|:-------|:--------|:-------------|
| `sigma_1` | σ₁ | Cross section for **primary collisions** (the primary body) |
| `sigma_2` | σ₂ | Cross section for **secondary collisions** (the secondary body) |
| `sigma_c` | σ_c | Cross section for **co-orbital captures** |
| `v` | v | Relative **encounter velocity** between the two bodies (in code units) |
| `m2` | m₂ | **Mass of the secondary** body (the primary mass is fixed at M₁ = 1) |
| `a` | a | **Semi-major axis** of the binary orbit (in code units) |

---

###  **Usage Example**

A working example of how to load and analyze this dataset is provided in the accompanying Jupyter notebook: example.ipynb
