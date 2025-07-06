# DNA, RNA & Protein Basics

**Module 1.1: DNA, RNA & Protein Basics**  
**Prerequisites:** None  
**Next:** [Biostatistics Refresher](Biostatistics-Refresher)

---

## 1. Concept & Motivation

All bioinformatics workflows start with the central dogma of molecular biology:

1. **DNA** stores the genetic information.
2. **RNA** is the transcribed intermediate.
3. **Proteins** are the translated functional products.

In this tutorial you will:

- Generate or load a DNA sequence
- Compute base‐composition statistics
- Transcribe DNA → RNA
- Translate DNA → Protein
- Interpret the numeric and biological meaning of each step

---

## 2. Data Description

We’ll work with a **synthetic DNA sequence** of 300 bp. This ensures everyone can follow along without downloading large files.

---

## 3. Hands-On Code

> **Tip:** Paste each of these into a Jupyter cell and run with **Shift + Enter**.

### 3.1 Generate a Random DNA Sequence
```python
from Bio.Seq import Seq
import random

# 1) Create a 300-bp random DNA string
bases = ["A", "C", "G", "T"]
dna_str = "".join(random.choices(bases, k=300))

# Wrap in a Biopython Seq object
dna = Seq(dna_str)

# Preview first 60 nt
print("DNA (1–60):", dna[:60], "…")
```
### Output:
```text
DNA (1–60): CCTCAGTAACCGAACTGATAACGAAGTCAAGCCGAAACGTGCTAGGACATGACTTCGGCA …
```