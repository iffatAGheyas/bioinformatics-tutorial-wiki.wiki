## BAM Processing with samtools

Once you have your SAM file, you can use **samtools** to convert, sort, index and gather basic statistics on your alignments.

### 1. Convert SAM → BAM  
```bash
# -b: output BAM; -S: input is SAM
samtools view -bS aln.bwa.sam > aln.bwa.bam

```
- **Why?**  
  BAM is compressed (~4–5× smaller than SAM) and indexed, which makes downstream operations (sorting, querying) much faster.


### 2. Sort the BAM
```bash
# -@ 8: use 8 threads; -o: output file
samtools sort -@ 8 -o aln.bwa.sorted.bam aln.bwa.bam

```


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