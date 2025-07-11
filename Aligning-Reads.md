### Aligning Reads

Once your reference is indexed, the next step is to map your sequencing reads and produce SAM/BAM files for downstream analysis.

- **BWA-MEM**  
  Best suited for short Illumina reads (100–300 bp). It performs a fast gapped alignment.  

```bash
  # map paired‐end reads, 8 threads
  bwa mem -t 8 \
    ref_genome.fa \
    raw_reads/simulated_small_R1.fastq \
    raw_reads/simulated_small_R2.fastq \
    > aln.bwa.sam
```
### **Bowtie2**
Also optimized for short reads, supports both “end‐to‐end” and “local” (soft-clipped) alignments.

```bash
# map against a Bowtie2 index (built earlier), 8 threads
bowtie2 -p 8 \
  -x ref_bt2_index \
  -1 raw_reads/simulated_small_R1.fastq \
  -2 raw_reads/simulated_small_R2.fastq \
  -S aln.bt2.sam
```

### **Minimap2**
Designed for long reads (PacBio/ONT), but also has a mode for short reads (-x sr).

```bash
# short-read mode
minimap2 -t 8 -x sr \
  ref_genome.fa \
  raw_reads/simulated_small_R1.fastq \
  raw_reads/simulated_small_R2.fastq \
  > aln.mm2.sam
```
## Converting & sorting
After alignment, convert and sort your SAM into a BAM file (faster to index & query):

```bash
# Convert SAM → BAM, sort, and index
samtools view -@ 8 -bS aln.bwa.sam | samtools sort -@ 8 -o aln.bwa.sorted.bam
samtools index aln.bwa.sorted.bam
```