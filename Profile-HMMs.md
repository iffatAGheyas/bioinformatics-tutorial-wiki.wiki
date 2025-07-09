# Module 2.3: Profile HMMs & Motif Finding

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
  \[ \text{PSSM}_{i,a} = \log_2 \frac{f_{i,a}}{p_a} \]  
  where \(f_{i,a}\) is the frequency of amino acid \(a\) at position \(i\), and \(p_a\) its background probability (e.g. \(1/20\)).  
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