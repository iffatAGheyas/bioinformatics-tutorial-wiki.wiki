# Intro to Biopython & Bioconductor

**Module 1.3: Intro to Biopython & Bioconductor**  
**Prerequisites:** [Biostatistics Refresher](Biostatistics-Refresher)  
**Next:** [Pairwise Alignment](Pairwise-Alignment)

---

## 1. Concept & Motivation

Bioinformatics relies on rich, community-maintained libraries for sequence I/O and basic analyses.  
- **Biopython** (Python) provides parsers and data structures for FASTA/FASTQ, sequence manipulation, annotation access, and BLAST wrappers.  
- **Bioconductor** (R) offers hundreds of packages for genomics, transcriptomics, annotation, and statistical analysis, tightly integrated into the R ecosystem.

In this module you will:
- Install and load Biopython & core Bioconductor packages  
- Read and write FASTA files in both environments  
- Compute simple metrics (sequence length, GC content)  
- Compare workflows between Python and R  

---

## 2. Installation & Setup

### 2.1 Biopython (Python)

Activate your venv (if not already):

```bash
cd "C:\Users\IAGhe\OneDrive\Documents\Bioinformatics"
bioenv\Scripts\activate
```
Install Biopython:
```python
pip install biopython
```
## 2.2 Bioconductor (R)
Install R from CRAN.
In an R console or RStudio run:
```r
install.packages("BiocManager")
BiocManager::install("Biostrings")
```
