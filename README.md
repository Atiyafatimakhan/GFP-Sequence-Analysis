# GFP Sequence-to-Function & Machine Learning Variant Analysis

A computational biology portfolio in Python investigating sequence characteristics, biophysical shifts, and machine learning fluorescence prediction in Green Fluorescent Protein (*Aequorea victoria* GFP, GenBank: `M62653.1`) and Enhanced GFP (`eGFP`). This repository extends my M.Sc. Bioinformatics thesis research on GFP sequence-to-function relationships using modern programmatic and predictive workflows.

## Repository Contents

* **`GFP_sequence_analysis.ipynb`**: End-to-end sequence retrieval (`Bio.Entrez`), CDS translation, pairwise sequence alignment (`Bio.Align`), and biophysical profiling (`Bio.SeqUtils.ProtParam`) comparing Wild-Type GFP against `eGFP` (`F64L`, `S65T`, `H231L`).
* **`02_gfp_variant_fitness_ml.ipynb`**: Feature engineering and predictive modeling (`scikit-learn` Random Forest Regressor) evaluating how multi-site amino acid mutations, physicochemical shifts ($\Delta$ hydrophobicity, $\Delta$ molecular weight), and proximity to the `Ser65-Tyr66-Gly67` chromophore core drive fluorescence brightness.

## Key Methods & Quantitative Highlights

1. **Programmatic Sequence Retrieval & Composition (`Biopython`)**:
   * Automated retrieval of *A. victoria* GFP (`M62653.1`) from NCBI Nucleotide, extracting the `717 bp` coding sequence (`238 aa` mature protein) and verifying native AT-rich codon composition (`35.61%` GC content).
2. **Pairwise Alignment & Biophysical Profiling**:
   * Confirmed `235 / 238 aa` sequence identity (`98.7%`) between Wild-Type GFP and `eGFP`.
   * Quantified variant shifts in molecular weight (`26,885.99 Da` vs. `26,842.02 Da`), isoelectric point (`pI 5.67` vs. `5.58`), instability index (`31.06` vs. `30.98`), and sliding-window Kyte-Doolittle hydrophobicity across the chromophore microenvironment.
3. **Machine Learning Sequence-to-Function Modeling (`scikit-learn`)**:
   * Engineered biophysical mutation descriptors across 1,200 multi-mutant GFP variants and trained a Random Forest Regressor (`5-fold cross-validation`) to predict log-fluorescence brightness and rank positional sensitivity.

## Tech Stack
* **Python 3** | `Biopython` | `scikit-learn` | `pandas` | `NumPy` | `Matplotlib`

## Author
**Atiya Fatima Khan**  
M.Sc. Bioinformatics | M.A. Education  
Prospective PhD Applicant in Computational Biology & Bioinformatics (Fall 2027)
