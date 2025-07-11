## BAM Processing with samtools

Once you have your SAM file, you can use **samtools** to convert, sort, index and gather basic statistics on your alignments.

### 1. Convert SAM → BAM  
```bash
samtools view -bS aln.bwa.sam > aln.bwa.bam
```
-bS tells samtools to output BAM and auto-detect SAM input.

### 2. Sort BAM
```bash
samtools sort aln.bwa.bam -o aln.bwa.sorted.bam
```
-Sorts reads by reference position, which is required for indexing and many downstream tools.

### 3. Index BAM
```bash
samtools index aln.bwa.sorted.bam
```
-Creates an index file (.bai) to allow fast random access (e.g. by genomic coordinate).

### 4. Quick Statistics
**-Flag statistics**
```bash
samtools flagstat aln.bwa.sorted.bam
```
Reports total reads, mapped reads, duplicates, etc.

**-Index statistics**
```bash
samtools idxstats aln.bwa.sorted.bam
```
Shows per-reference (chromosome/contig) read counts and lengths.