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

2. **bedtools genomecov**  

```bash
 # Per‐base coverage (same as samtools depth)
bedtools genomecov -ibam aln.sorted.bam -d > cov_per_base.txt

# Generate a bedGraph of contiguous regions with the same coverage
bedtools genomecov -ibam aln.sorted.bam -bga > coverage.bedgraph
```

- **`-d`**: report depth at each base  
     - **`-bga`**: emit BED-formatted blocks (`chrom start end depth`) for efficient visualization  
     - View `coverage.bedgraph` in IGV or other genome browsers to see coverage peaks, gaps, and overall uniformity.

With these tools you can assess both **how many reads** cover each position and **how evenly** your sequencing spans the genome—critical QC metrics before calling variants or quantifying expression.  

2. **bedtools genomecov**  
     Provides more flexible summary and output options:
```bash
# Per‐base coverage (same as samtools depth)
bedtools genomecov -ibam aln.bwa.sorted.bam -d > cov_per_base.txt
# Generate a bedGraph of contiguous regions with the same coverage
bedtools genomecov -ibam aln.bwa.sorted.bam -bga > coverage.bedgraph
```

  - **`-d`**: report depth at each base  
     - **`-bga`**: emit BED-formatted blocks (`chrom start end depth`) for efficient visualization  
     - View `coverage.bedgraph` in IGV or other genome browsers to see coverage peaks, gaps, and overall uniformity.

With these tools you can assess both **how many reads** cover each position and **how evenly** your sequencing spans the genome—critical QC metrics before calling variants or quantifying expression.  





