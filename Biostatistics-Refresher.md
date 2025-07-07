# Biostatistics Refresher

**Module 1.2: Biostatistics Refresher**  
**Prerequisites:** [DNA, RNA & Protein Basics](DNA-RNA-Protein-Basics)  
**Next:** [Intro to Biopython & Bioconductor](Intro-to-Biopython-and-Bioconductor)

---

## 1. Concept & Motivation

Statistical analysis underpins nearly every bioinformatics workflow—from identifying differentially expressed genes to modeling genotype–phenotype associations. In this module we’ll cover:

1. **Descriptive statistics**: mean, median, variance, standard deviation.  
2. **Data visualization**: histograms, boxplots.  
3. **Hypothesis testing**: two‐sample t‐test.  
4. **Simple linear regression**: fitting and interpreting a trend line.

---

## 2. Data Description

We’ll simulate two small datasets:

- **Group A** and **Group B**: expression values for a hypothetical gene under two conditions (50 samples each).  
- **X & Y**: paired continuous variables with a linear relationship plus noise.

All data are generated on‐the‐fly with NumPy, so you don’t need any external files.

---

## 3. Hands-On Code

> **Tip:** If you haven’t installed SciPy yet, run `!pip install scipy` in a notebook cell first.

### 3.1 Generate & Peek at Data
