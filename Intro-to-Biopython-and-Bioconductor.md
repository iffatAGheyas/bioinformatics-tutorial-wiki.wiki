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
Optional: register R in Jupyter with IRkernel:

```r
install.packages("IRkernel")
IRkernel::installspec(user = TRUE)

```

# 3. Hands-On Code
# 3.1 Biopython: FASTA I/O & GC Content

Create a toy FASTA file in Python or upload your own to your notebook folder. In a notebook cell:

```python
from Bio import SeqIO
from Bio.SeqUtils import gc_fraction
from pathlib import Path
import pandas as pd

# 1) Write a small FASTA (if you don't have one already)
fasta_path = Path("toy.fasta")
if not fasta_path.exists():
    with open(fasta_path, "w") as f:
        f.write(">seq1\nATGCGTACGTAGCTAGCTAGCTAGCTA\n"
                ">seq2\nCGATCGATCGATCGTTAGCTAGGCTAG\n")

# 2) Parse and summarize
records = list(SeqIO.parse(fasta_path, "fasta"))
summary = []
for rec in records:
    summary.append({
        "ID":     rec.id,
        "Length": len(rec.seq),
        "GC%":    gc_fraction(rec.seq) * 100
    })

df = pd.DataFrame(summary)
df
```

**What this does:**

- `SeqIO.parse` reads each record as a `SeqRecord`.  
- `GC()` computes percentage of G + C bases.  

### Output:
![image](https://github.com/user-attachments/assets/d2c5da47-6906-45f1-94f8-5168cdc7cad2)

## 3.2 Bioconductor: FASTA I/O & GC Content
In an R notebook or R Studio script:
```r
library(Biostrings)
fasta_path <- "toy.fasta"
dna_set    <- readDNAStringSet(fasta_path)
lengths    <- width(dna_set)
gc         <- letterFrequency(dna_set, letters = c("G","C"), as.prob = TRUE)
gc_percent <- rowSums(gc) * 100
df <- data.frame(
  ID         = names(dna_set),
  Length     = lengths,
  GC_percent = gc_percent
)
print(df)

```
### Output:
![image](https://github.com/user-attachments/assets/5f42f2be-1541-4ba5-bd18-744e15ad3bc6)

**What this does:**

- `readDNAStringSet` loads all sequences into a `DNAStringSet`.  
- `letterFrequency` tallies base frequencies by letter.  

#### 4. Interpretation & Discussion

- Both **Biopython** and **Biostrings** offer concise, high-performance routines for sequence I/O.  
- Python workflow seamlessly integrates with **pandas** for downstream analysis and plotting.  
- R/Bioconductor emphasizes specialized genomic data structures and statistical models.  
- Being fluent in both allows you to leverage the best package for each task.  

#### 5. Exercises

1. **Write & read FASTQ**  
   - In Biopython:  
     ```python
     SeqIO.write([...], "toy.fastq", "fastq")
     ```  
   - In Biostrings: explore the **ShortRead** package  
     ```r
     BiocManager::install("ShortRead")
     ```  

2. **Motif search**  
   - Biopython: use  
     ```python
     Seq.count("ATG")
     # or
     from Bio import motifs
     ```  
   - Bioconductor:  
     ```r
     matchPattern("ATG", dna_set)
     ```  

3. **Batch processing**  
   - Python: write a loop to process multiple FASTA files in a folder.  
   - R: use  
     ```r
     files <- list.files(pattern="*.fasta")
     lapply(files, readDNAStringSet)
     ```  

4. **Extend**  
   - Load a real human mitochondrial FASTA from NCBI via  
     - **Biopython**: `Bio.Entrez`  
     - **rentrez** (R)  

_End of Module 1.3_  
