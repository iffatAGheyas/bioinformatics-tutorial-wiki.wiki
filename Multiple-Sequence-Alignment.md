
# Module 2.2: Multiple Sequence Alignment (in R)

**Prerequisites:** [Pairwise Alignment](Pairwise-Alignment)  
**Next:** [Profile HMMs & Motif Finding](Profile-HMMs-and-Motif-Finding)

---

## 1. Purpose

Perform a multiple sequence alignment (MSA) of three related protein sequences in R, using Bioconductor’s **msa** package (which wraps Clustal Omega, MUSCLE and ClustalW). We will:

1. Read an input FASTA (`msa.fasta`) containing three sequences.  
2. Align them with **Clustal Omega**.  
3. Inspect the alignment object and derive a consensus sequence.  
4. Save the aligned FASTA for downstream use.

---

## 2. Dependencies & Installation

Run this **once** in an R console (or the first notebook cell):

```r
if (!requireNamespace("BiocManager", quietly=TRUE))
    install.packages("BiocManager")

BiocManager::install(c("msa","Biostrings"))

```
- **msa**: performs MSA (ClustalW/Ω, MUSCLE)  
- **Biostrings**: handles FASTA I/O and sequence object  

