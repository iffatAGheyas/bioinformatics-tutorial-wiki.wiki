## BAM Processing with samtools

Once you have your SAM file, you can use **samtools** to convert, sort, index and gather basic statistics on your alignments.

### 1. Convert SAM → BAM  
```bash
samtools view -bS aln.bwa.sam > aln.bwa.bam
```