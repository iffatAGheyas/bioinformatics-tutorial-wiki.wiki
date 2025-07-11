**Coverage & Depth Analysis**  
  After mapping and preparing a sorted, indexed BAM, you can quantify how deeply and how uniformly your reads cover the reference.

  1. **samtools depth**  
     Outputs per‐position coverage in a simple three‐column format:
```bash
 # Compute depth at every position
samtools depth aln.bwa.sorted.bam > depth.tsv
```
  - **Format:**  
```text
CHROM   POS   DEPTH
NC_000913.3   1    30
NC_000913.3   2    29
```
- **Average depth:**  
```bash
awk '{sum+=$3; count++} END {print "Avg depth =", sum/count}' depth.tsv
```
- **Breadth of coverage (fraction ≥1×):**  
```bash
 awk '$3>0{cov++} END {print "Breadth =", cov/NR*100 "%"}' depth.tsv
```