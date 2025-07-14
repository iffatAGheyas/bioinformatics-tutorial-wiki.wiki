#### 4.3.4 Adapter & Quality Trimming

Before alignment, it’s best practice to remove sequencing adapters and low-quality bases. Trimming improves mapping rates and reduces false positives.

**Tools & Installation**

```bash
# via Bioconda
conda install -c bioconda cutadapt trimmomatic
```
**Cutadapt (Python)**

```bash
# Paired-end trimming example
cutadapt \
  -a AGATCGGAAGAGC \            # 3' adapter for R1
  -A AGATCGGAAGAGC \            # 3' adapter for R2
  -q 20,20 \                    # trim low-quality bases (Q<20) at both ends
  --minimum-length 30 \         # drop reads shorter than 30 nt after trimming
  -o trimmed/SampleA_R1.trimmed.fastq.gz \
  -p trimmed/SampleA_R2.trimmed.fastq.gz \
  raw_data/SampleA_R1.fastq.gz \
  raw_data/SampleA_R2.fastq.gz \
  > qc/cutadapt/SampleA.cutadapt.log

```
Typical cutadapt log (qc/cutadapt/SampleA.cutadapt.log):

```bash
This is cutadapt (cutadapt 3.5)
Command line parameters: -a AGATCGGAAGAGC -A AGATCGGAAGAGC -q 20,20 --minimum-length 30 …
Processing reads on 1 core in paired-end mode ...
Finished in 00:01:12
=== Summary ===
Total read pairs processed:            10,000,000
  Read 1 with adapter:                 4,500,000 (45.0%)
  Read 2 with adapter:                 4,450,000 (44.5%)
  Both reads too short:                  200,000 (2.0%)
Pairs kept:                            9,300,000 (93.0%)
Total basepairs processed:          3,000,000,000 bp
  Quality-trimmed:                    150,000,000 bp (5.0%)
```