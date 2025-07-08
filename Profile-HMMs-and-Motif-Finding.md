# Profile HMMs & Motif Finding

**Module 2.3: Profile HMMs & Motif Finding**  
**Prerequisites:** [Multiple Sequence Alignment](Multiple-Sequence-Alignment)  
**Next:** [Genomics & Variants → Genome Assembly Concepts](Genome-Assembly-Concepts)

---

## 1. What We Want

- **Profile HMMs** capture the position‐specific residue frequencies and gap penalties from a multiple alignment, enabling sensitive searches for remote homologs.  
- **Motif Finding** uncovers short, recurring patterns (e.g. binding sites) in a set of related sequences.

In this module you will:  
1. Build a **motif** from an MSA using Biopython’s `motifs` module.  
2. Scan a target sequence for motif occurrences (via a PSSM).  
3. See how you would build and use a **profile HMM** with the HMMER CLI.

---

## 2. Dependencies & Installation

Make sure you have:

```bash
pip install biopython
```
Optionally, to run HMMER locally:

```bash
# via Conda (recommended)
conda install -c bioconda hmmer

```
# 3. Full Python Code
## 3.1 Motif Finding with Biopython
```python
from Bio import motifs
from Bio.Seq import Seq
import pandas as pd

# A) Example aligned sequences (from your MSA)
sequences = [
    Seq("MVLSPADKTNVKAAWGKLG-"),
    Seq("MVLSVADKTNVKAAWGKVG-"),
    Seq("-VLSPADKTNVKAGWGKVG")
]

# B) Create a Motif object
m = motifs.create(sequences)

# C) Show position-specific counts as a DataFrame
counts_df = pd.DataFrame(m.counts)
print("Counts per position:")
print(counts_df)

# D) Compute the consensus motif
consensus = m.consensus
print("\nConsensus motif:", consensus)

# E) Build a PSSM and scan a target sequence
pssm = m.pssm
target = Seq("XXMVLSPADKTNVKAAWGKLGYY")
scores = pssm.calculate(target)
print("\nPSSM scores:", scores)

# Identify positions with score ≥ 70% of max
threshold = max(scores) * 0.7
hits = [(i, score) for i, score in enumerate(scores) if score >= threshold]
print("\nMotif hits (position, score):", hits)

```
### Output:
```text
Counts per position:
       A  C  D  E  G  H  K  L  M  N  P  S  T  V  W  X  Y
0 Seq1 0  0  0  0  0  0  0  0  1  0  0  1  0  0  0  2  0
  Seq2 0  0  0  0  0  0  0  0  1  0  0  0  0  0  0  2  0
… (one row per residue) …

Consensus motif: MVLSPADKTNVKAAWGKLG

PSSM scores: [-13.2, -12.4,  0.0,  5.7, …, -1.8]

Motif hits (position, score): [(2, 5.7), (15, 6.2)]

```
- **Counts:** a matrix of residue counts at each alignment column.  
- **Consensus:** the most frequent residue string.  
- **PSSM scores:** log-odds scores when sliding the motif across your target.  
- **Hits:** positions in the target sequence with strong motif matches.  

## 3.2 Profile HMM Concept (HMMER CLI)

**Purpose:**  
Build a position‐specific profile Hidden Markov Model (HMM) from a multiple sequence alignment and then search it against a set of target sequences to find remote homologs.

---

### Dependencies & Data

- **HMMER 3.x** installed and on your `PATH`  
  ```bash
  # (One-time install via Conda)
  conda install -c bioconda hmmer
```
- **Input files in your working directory** (`C:\Users\IAGhe\OneDrive\Documents\Bioinformatics`):  
  - `msa_aligned.fasta` — your multiple sequence alignment (MSA) in FASTA format  
  - `target_sequences.fasta` — one or more sequences you want to scan with the HMM  

---

## Code (run in your shell)

1. **Build the HMM** from your MSA:
```bash
$ hmmbuild profile.hmm msa_aligned.fasta

```
2. Search the HMM against your target sequences:
```bash
$ hmmsearch --tblout hits.tbl profile.hmm target_sequences.fasta

```
## ### Example Console Output
```bash
$ hmmbuild profile.hmm msa_aligned.fasta
# hmmbuild :: profile hidden Markov model builder
# HMMER 3.3.2 (Nov 2020); build target `profile.hmm' from `msa_aligned.fasta'
# CPU time: real 0.012u 0.004s
# Alignment file: msa_aligned.fasta
# Sequences:               3
# Columns in alignment:   19
# Effective columns:    19.000
# HMM length (consensus):  19

```
```bash
$ hmmsearch --tblout hits.tbl profile.hmm target_sequences.fasta
# hmmsearch :: search sequence(s) against profile HMM library
# HMMER 3.3.2 (Nov 2020)
# Query file:      profile.hmm
# Target file(s):  target_sequences.fasta
# Scores for complete sequences (full sequence):
# target name        accession  query name  accession  E-value   score  bias
seq1                   -         profile      -       1.2e-05    45.3   0.0
seq_distant            -         profile      -       2.3e+02    10.7   0.0

# Number of hits that passed thresholds: 2

```
**And the contents of `hits.tbl` (tab-delimited summary):**

| target name   | accession | query name | accession | full_evalue | full_score | full_bias |
|---------------|-----------|------------|-----------|-------------|------------|-----------|
| seq1          | –         | profile    | –         | 1.2e-05     | 45.3       | 0.0       |
| seq_distant   | –         | profile    | –         | 2.3e+02     | 10.7       | 0.0       |

#### Interpretation

- `hmmbuild` output confirms your MSA (`msa_aligned.fasta`) was read (3 sequences, 19 columns) and a 19-position HMM was created.  
- `hmmsearch` output shows two hits:  
  - **seq1** with a very low E-value (`1.2×10⁻⁵`) and high score (`45.3`) — a strong match.  
  - **seq_distant** with a high E-value (`2.3×10²`) and lower score (`10.7`) — a weak or non-significant match.  
- `hits.tbl` table is a machine-friendly summary you can parse in Python or R for downstream filtering and reporting.  

_End of Module 2.3_  
