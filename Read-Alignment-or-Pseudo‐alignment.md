## 4.4 Read Alignment & Pseudo-alignment

Mapping your trimmed reads to a reference (genome or transcriptome) is a key step. You have two main approaches:

1. **Genome-based alignment** (full spliced mapping)  
   - STAR or HISAT2  
   - produces BAM files for QC, visualisation, and gene-level counting

2. **Alignment-free quantification** (quasi-mapping)  
   - Salmon or Kallisto  
   - directly estimates transcript abundances (fast, low RAM)

---

### 4.4.1 Genome-based: STAR

**Installation**

```bash
conda install -c bioconda star
```
**Index the genome (once)**

```bash
# assume ref.fa and GTF gene model in ref/
STAR --runThreadN 8 \
     --runMode genomeGenerate \
     --genomeDir ref/star_index \
     --genomeFastaFiles ref/ref.fa \
     --sjdbGTFfile ref/annotations.gtf \
     --sjdbOverhang 100

```