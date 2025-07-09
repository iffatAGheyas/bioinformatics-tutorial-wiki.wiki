# Profile HMMs & Motif Finding

**Module 2.3: Profile HMMs & Motif Finding**  
**Prerequisites:** [Multiple Sequence Alignment](Multiple-Sequence-Alignment)  
**Next:** [Genomics & Variants → Genome Assembly Concepts](Genome-Assembly-Concepts)

---

**In this module we will**  
1. Understand what **motifs** and **profile HMMs** are, and why they’re so powerful for detecting conserved patterns in proteins.  
2. See how a **Position-Specific Scoring Matrix (PSSM)** (a.k.a. PWM) is the simplest form of a profile, and how a profile HMM generalizes it.  
3. Build and scan a PSSM in R to find your motif in a longer sequence.  
4. (Optional) Build a full profile HMM—either in pure R (`aphid`) or via the HMMER CLI—and search a target database.  

---

## 1. Concepts

### 1.1 Motif Finding  
A **motif** is a short, biologically meaningful sequence pattern (e.g. an enzyme active‐site, DNA-binding loop, glycosylation site). Given a set of aligned, related sequences:

- We derive a **Position-Frequency Matrix (PFM)** that counts how often each residue appears at each column.  
- We convert the PFM into a **Position-Specific Scoring Matrix (PSSM/PWM)** of log-odds scores:  
  
![image](https://github.com/user-attachments/assets/1c7f3150-a4e0-499a-b4b8-a726dd6e9514)

- Sliding the PSSM over a longer “target” sequence lets us score every window for how well it matches the motif.

### 1.2 Profile Hidden Markov Models (HMMs)  
A **profile HMM** extends the idea of a PSSM by:

- **Modeling insertions and deletions** explicitly via state transitions (match, insert, delete).  
- **Learning emission probabilities** at each match state (like a PSSM column) plus transition probabilities between states.  
- Providing a rigorous **likelihood score** for any sequence against your family model—much more sensitive for remote homolog detection.

---

## 2. How PSSM and Profile HMM Connect

| Feature                  | PSSM / PWM                   | Profile HMM                      |
|--------------------------|------------------------------|----------------------------------|
| Emissions per position   | Log-odds scores only         | Full emission probability table  |
| Gaps                     | Implicit (all gaps penalized equally) | Explicit insert/delete states |
| Transitions              | None                         | Match ↔ Insert ↔ Delete probabilities |
| Scoring                  | Sum of per-position scores   | Viterbi / Forward algorithm     |
| Sensitivity              | Good for close motifs        | Higher, for remote homologs      |

**In practice** you often start with a PSSM to visualize your motif, then build a profile HMM for database searches.

---

## 3. Module Contents

1. **PSSM Motif Scanning in R**  
   - Build the PSSM from your MSA (`msa_aligned.fasta`)  
   - Slide and score windows in a target sequence  
   - Report windows above a threshold (e.g. 70% of max)

2. **Profile HMM Construction & Search** (choose one):  
   - **Pure R (`aphid` package)**  
     - Install: `install.packages("aphid")`  
     - Build a PHMM from your MSA  
     - Score sliding windows or run a Viterbi alignment  
   - **HMMER CLI** (if you have it)  
     - `hmmbuild profile.hmm msa_aligned.fasta`  
     - `hmmsearch --tblout hits.tbl profile.hmm target_sequences.fasta`

3. **Result Interpretation**  
   - Compare PSSM vs. HMM hits  
   - Visualize motif logos (e.g. with `seqLogo` or `ggseqlogo`)  
   - Discuss sensitivity vs. specificity, pseudocount effects, thresholding

4. **Exercises**  
   - Vary the background model (e.g. BLOSUM frequencies)  
   - Tune pseudocounts in the HMM  
   - Scan a small protein database and plot ROC curves  
   - Fetch a known PROSITE motif, build its PSSM/HMM, and validate on Swiss-Prot

---

## 4. Dependencies & Installation

```r
# Bioconductor for sequence I/O & MSA handling
if (!requireNamespace("BiocManager", quietly=TRUE))
    install.packages("BiocManager")
BiocManager::install(c("Biostrings","msa"))

# CRAN for pure-R HMMs & motif utilities
install.packages(c("aphid","seqLogo","ggseqlogo"))
```
### 3.1 PSSM Motif Scanning in R

Below is the full R script you can copy-&-paste into RStudio (or your R console) to scan a protein motif via a PSSM.  It reads your aligned MSA, builds a log-odds matrix, slides it over a target, and reports high-scoring windows.

```r
# Full R code for protein PSSM motif scanning (fixed indexing)

# 1. Load required package
library(Biostrings)

# 2. Read your aligned MSA (3 sequences × 19 columns)
msa_aligned <- readAAStringSet("msa_aligned.fasta")

# 3. Build the position‐frequency matrix (PFM)
cm_all   <- consensusMatrix(msa_aligned, as.prob = FALSE)
AA_order <- c("A","C","D","E","F","G","H","I","K","L",
              "M","N","P","Q","R","S","T","V","W","Y")
pfm      <- cm_all[AA_order, , drop = FALSE]

# 4. Convert counts → frequencies
n_seqs <- length(msa_aligned)
freqs  <- pfm / n_seqs

# 5. Define uniform background probabilities
bg <- setNames(rep(1/20, length(AA_order)), AA_order)

# 6. Compute the log-odds PSSM
pssm <- log2(freqs / bg)

# 7. Prepare your target sequence and sliding windows
target <- "XXMVLSPADKTNVKAAWGKLGYY"
t_aa   <- strsplit(target, "")[[1]]
w      <- ncol(pssm)                   # window width = 19
pos    <- seq_len(length(t_aa) - w + 1)

# 8. Identify windows containing only standard amino acids
valid_pos <- Filter(function(i) {
  all(t_aa[i:(i + w - 1)] %in% AA_order)
}, pos)

# 9. Score each valid window with numeric indices
scores <- setNames(rep(NA_real_, length(pos)), pos)
for (i in valid_pos) {
  window   <- t_aa[i:(i + w - 1)]
  row_idx  <- match(window, AA_order)    # numeric row indices
  col_idx  <- seq_len(w)                 # 1:w
  scores[as.character(i)] <- sum(pssm[cbind(row_idx, col_idx)])
}

# 10. Print all window scores
cat("PSSM window scores (NA = skipped):\n")
print(scores)

# 11. Compute threshold (70% of max) and report hits
threshold <- max(scores, na.rm = TRUE) * 0.7
hits      <- as.numeric(names(scores)[scores >= threshold])
cat("\nWindows ≥ 70% of max (", round(threshold, 1), "):\n", hits, "\n", sep = "")
```
### Example Console Output
![image](https://github.com/user-attachments/assets/76405583-0d0c-4f18-a76b-f9e127e9464f)
- **Windows 1 & 2 → NA:** skipped because they include the non-standard “X” residues.  
- **Window 3 → 78.78:** the exact consensus motif `MVLSPADKTNVKAAWGKLG` scores highest.  
- **Windows 4 & 5 → –Inf:** include a residue with zero frequency in that column of the MSA (`log₂(0) = –∞`).  

**Threshold = 0.7 × 78.78 ≈ 55.1:** only window 3 exceeds this, pinpointing the motif’s location in the target.

This completes the PSSM Motif Scanning portion of Module 2.3.  
---
## # Profile HMM Construction & Search (Pure R, aphid)
### 1. Install dependencies
```r
# run once in a fresh R session
install.packages("aphid", repos = "https://cloud.r‐project.org")
BiocManager::install("Biostrings")          # if you haven’t already

```
### 2. Build the Profile HMM
```r
library(Biostrings)  # FASTA I/O
library(aphid)       # PHMM algorithms

# 2.1 Read your aligned MSA (3 seq × 19 cols)
msa_aligned <- readAAStringSet("msa_aligned.fasta")

# 2.2 Convert to a list of plain character vectors
alignment_list <- lapply(
  as.character(msa_aligned),
  function(s) strsplit(s, split = "")[[1]]
)

# 2.3 Derive the PHMM with a small pseudocount
AA_order <- c("A","C","D","E","F","G","H","I","K","L",
              "M","N","P","Q","R","S","T","V","W","Y")
phmm <- derivePHMM(
  alignment_list,
  symbols    = AA_order,
  pseudocount = 0.01
)

# 2.4 Inspect the model structure
str(phmm)
# ── List of 16 ──
#  $ core       : num [1:19] 1 1 1 1 1 1 ...
#  $ insert     : logi [1:19] FALSE FALSE ...
#  $ delete     : logi [1:19] FALSE FALSE ...
#  $ start      : num [1:3] 0.3333 0.3333 0.3333
#  $ end        : num [1:3] 0.000 0.000 0.000
#  … plus other slots (A, E, qa, qe, weights, etc.)
#  attr(*, "class") = "PHMM"

```
**Output:**
![image](https://github.com/user-attachments/assets/6a5daad3-a9ca-49c8-8187-0aea1adb962e)

### 3. Slide & Score Windows
```r
# 3.1 Prepare your target sequence
target     <- "XXMVLSPADKTNVKAAWGKLGYY"
t_letters  <- strsplit(target, "")[[1]]
w          <- length(phmm$core)              # window width = 19
positions  <- seq_len(length(t_letters) - w + 1)

# 3.2 Score each valid window with the forward algorithm
scores_hmm <- setNames(rep(NA_real_, length(positions)), positions)
for (i in positions) {
  window <- t_letters[i:(i + w - 1)]
  if (all(window %in% AA_order)) {
    fw <- forward(phmm, window, odds = TRUE)
    scores_hmm[i] <- fw$score
  }
}

# 3.3 Display the per-window log-odds scores
cat("PHMM window scores (NA = skipped):\n")
print(scores_hmm)

```
**Output:**
![image](https://github.com/user-attachments/assets/94339c9a-017c-47d8-ae83-f98666c91291)

### ## 4. Find the Best Hit
```r
best_pos <- which(scores_hmm == max(scores_hmm, na.rm = TRUE))
cat("\nBest-scoring window position:", best_pos, "\n")
```
**Output**

![image](https://github.com/user-attachments/assets/969b2b4a-6079-473d-a33d-d1e4d84d408c)


### 5. Viterbi Alignment of the Full Sequence
```r
vt <- Viterbi(phmm, t_letters)
cat("\nViterbi log-odds for full target:\n", vt$score, "\n", sep = "")

```
**Output:**

![image](https://github.com/user-attachments/assets/aebbf595-d883-4d6d-b967-b18fca370918)

# Profile HMM Construction & Search (HMMER CLI)

In this section we’ll see how to install and run the HMMER command-line tools under WSL Ubuntu to build a profile HMM from your multiple sequence alignment and then search it against a small FASTA of targets.

## A. Installing WSL & HMMER

1. **Enable WSL & install Ubuntu**  
   Open PowerShell as **Administrator** and run:
```powershell
wsl --install
```
This will download & install the latest Windows Subsystem for Linux and Ubuntu.

2. **Launch Ubuntu**  
   Hit the Windows (⊞) key, type **Ubuntu**, and open it.

3. **Install HMMER**  
   In the Ubuntu terminal, run:
   ```bash
   sudo apt-get update
   sudo apt-get install -y hmmer
```
This makes `hmmbuild` and `hmmsearch` available in your WSL environment.

## B. Prepare Your Files

Make sure your working directory contains:

- `msa_aligned.fasta` — your MSA of related protein sequences (e.g. 3 seq × 19 cols).  
- `target_sequences.fasta` — the FASTA of one or more longer query sequences.  

If you need to create `target_sequences.fasta`, you can do:
```bash
cd /mnt/c/Users/IAGhe/OneDrive/Documents/Bioinformatics

cat > target_sequences.fasta << 'EOF'
>myTarget1
XXMVLSPADKTNVKAAWGKLGYY
>myTarget2
GGTAVLSADKTNVKAAWGKVGAA
EOF
```
## C. Build the Profile HMM
```bash
cd /mnt/c/Users/IAGhe/OneDrive/Documents/Bioinformatics
hmmbuild profile.hmm msa_aligned.fasta

```
### Expected Output:
```text
# hmmbuild :: profile HMM construction from multiple sequence alignments
# HMMER 3.4 (Aug 2023); http://hmmer.org/
# input alignment file:    msa_aligned.fasta
# output HMM file:         profile.hmm
#
# idx  name         nseq  alen  mlen  eff_nseq  re/pos  description
# 1    msa_aligned  3     19    19    3.00      2.597
# CPU time: 0.00u 0.00s 00:00:00.00 Elapsed: 00:00:00.01
```
Here you see that HMMER read your 3-sequence alignment of length 19 and built a profile HMM in `profile.hmm`.

## D. Search Your Targets
```bash
hmmsearch --tblout hits.tbl profile.hmm target_sequences.fasta

```
This runs your HMM against each sequence in target_sequences.fasta and writes a simple table to hits.tbl.

## E. View the Hits Table
```bash
cat hits.tbl

```
### Sample hits.tbl
```nginx
# target name  accession  query name  accession  E-value    score   bias  E-value   score   bias  exp   N  ...  
myTarget1      -          msa_aligned -          1.1e-19    57.0    2.7   1.2e-19   56.9    2.7    1.0   1  ...
myTarget2      -          msa_aligned -          7.7e-15    41.6    5.7   1.0e-14   41.2    5.7    1.2   1  ...
# Program:     hmmsearch
# Version:     3.4 (Aug 2023)
# Query file:  profile.hmm
# Target file: target_sequences.fasta
# Date:        Wed Jul 9 17:45:31 2025

```
Both targets passed HMMER’s default reporting thresholds.

## F. Interpreting the Results

- **target name:** Your sequence IDs (e.g. `myTarget1`, `myTarget2`).  
- **E-value (full sequence):** Estimated number of false positives (lower = more significant).  
- **score (full sequence):** Bit-score; higher means a better overall match.  
- **bias:** Composition bias correction term (keep this low).  
- **best domain stats:** E-value/score/bias for the single highest-scoring domain.  
- **exp:** Expected number of domains in a random model.  
- **N:** Number of domains reported.  
- The remaining columns report how the alignment spans match/insert/delete states.  

In this example, `myTarget1` (E=1.1 × 10⁻¹⁹, score=57.0) is the strongest hit, followed by `myTarget2` (E=7.7 × 10⁻¹⁵, score=41.6).  
