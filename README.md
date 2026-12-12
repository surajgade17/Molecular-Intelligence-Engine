# Molecular Intelligence Engine
### Molecular Descriptor Profiling & Lipinski Rule-of-Five Screening
 
An RDKit-based cheminformatics pipeline that loads a molecule dataset from SMILES, validates and canonicalizes structures, computes physicochemical descriptors, screens each molecule against Lipinski's Rule of Five, and generates summary figures.
 
---
 
## Results at a Glance
 
| Metric | Value |
|---|---|
| Molecules loaded | 201 |
| Valid structures | 201 (100% validity) |
| Invalid structures | 0 |
| Unique canonical SMILES | 201 |
| Meeting all four Ro5 criteria | 199 / 201 (99.0%) |
| RDKit version | 2026.09.3 |
 
**Dataset composition:** 24 reference (known drug) molecules + 177 generated demo structures.
 
**Ro5 exceptions (3 of 4 criteria met):**
- **Montelukast**: MW 419.0, LogP 5.84 (LogP > 5)
- **Sertraline**: MW 340.7, LogP 5.61 (LogP > 5)
 
### Descriptor Medians
 
| Descriptor | Median |
|---|---|
| Molecular Weight (MW) | 139.13 |
| Exact Mass | 139.04 |
| LogP | 1.87 |
| TPSA | 20.23 |
| H-Bond Donors | 1 |
| H-Bond Acceptors | 1 |
| Rotatable Bonds | 1 |
| Aromatic Rings | 1 |
| Heavy Atoms | 10 |
| Fraction Csp3 | 0.222 |
 
> Note: the low medians reflect the dataset, which is dominated by small generated demo structures. Interpret them as properties of this dataset, not of drug-like space in general.
 
---
 
## Pipeline
 
1. **Load** the input CSV (`DRUGIVA_Project_01_Molecule_Dataset_200plus.csv`)
2. **Parse and validate** SMILES with RDKit; log failures to `invalid_smiles_log.csv`
3. **Canonicalize** SMILES and check uniqueness
4. **Compute descriptors** (MW, exact mass, LogP, TPSA, HBD, HBA, rotatable bonds, aromatic rings, heavy atoms, Fsp3)
5. **Apply Lipinski Ro5**: MW ≤ 500, LogP ≤ 5, HBD ≤ 5, HBA ≤ 10
6. **Export** results table, run summary and figures
 
---
 
## Repository Contents
 
```
DRUGIVA_Project_01_Results/
├── README.md
├── run_summary.json                  # run metadata and descriptor medians
├── molecular_descriptor_results.csv  # per-molecule descriptors + Ro5 flags
├── invalid_smiles_log.csv            # structures that failed parsing (empty this run)
└── figures/
    ├── 01_descriptor_distributions.png
    ├── 02_logp_vs_tpsa.png
    ├── 03_descriptor_correlation.png
    ├── 04_highest_molecular_weights.png
    └── 05_structure_gallery.png
```
 
### Output Columns (`molecular_descriptor_results.csv`)
 
| Column | Description |
|---|---|
| `MoleculeID` | Molecule name / identifier |
| `SMILES` / `Canonical_SMILES` | Input and RDKit-canonical SMILES |
| `Dataset_Type` | `Reference molecule` or `Generated demo structure` |
| `MW`, `Exact_Mass` | Molecular weight and monoisotopic mass |
| `LogP` | Crippen LogP |
| `TPSA` | Topological polar surface area (Å²) |
| `HBD`, `HBA` | H-bond donors / acceptors |
| `Rotatable_Bonds`, `Aromatic_Rings`, `Heavy_Atoms` | Structural counts |
| `Fraction_CSP3` | Fraction of sp3 carbons |
| `MW_<=500`, `LogP_<=5`, `HBD_<=5`, `HBA_<=10` | Per-rule pass flags (1 = pass) |
| `RO5_Rules_Met` | Number of rules passed (0–4) |
| `RO5_Heuristic` | Text label, e.g. "Meets all four criteria" |
 
---
 
## Figures
 
| Figure | Shows |
|---|---|
| `01_descriptor_distributions.png` | Histograms of key descriptors |
| `02_logp_vs_tpsa.png` | Lipophilicity vs polarity scatter |
| `03_descriptor_correlation.png` | Descriptor correlation heatmap |
| `04_highest_molecular_weights.png` | Heaviest molecules in the set |
| `05_structure_gallery.png` | 2D structure depictions |
 
---
 
## Reproducing
 
```bash
pip install rdkit pandas numpy matplotlib seaborn
```
 
Run the project notebook/script (Google Colab or Kaggle) with the input dataset in the working directory. Outputs are written to the results folder above.
 
---
 
## Limitations
 
- Ro5 is a **heuristic** for oral drug-likeness, not a prediction of activity or safety.
- Crippen LogP is a calculated estimate, not an experimental value.
- 177 of 201 molecules are generated demo structures, so dataset-wide statistics are not representative of real drug libraries.
- No bioactivity, ADMET or toxicity modelling is included.
 
## Next Steps
 
- Add QED, SA score and PAINS/Brenk filters
- Extend to Veber rules and a bioavailability radar
- Replace demo structures with ChEMBL-sourced compounds
- Link descriptors to bioactivity for QSAR modelling
 
---
 
## Author
 
**Suraj Gade**
MSc Chemistry (Organic), Sanjivani University
LinkedIn: [linkedin.com/in/surajgade](https://linkedin.com/in/surajgade) · Email: gadesuraj1712@gmail.com

 
