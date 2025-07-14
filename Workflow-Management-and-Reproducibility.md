### 4.8 Workflow Management & Reproducibility

Complex RNA-Seq analyses involve many steps and tools.  Automating and containerizing your pipeline ensures reproducibility, ease of maintenance, and portability.

---

#### 4.8.1 Snakemake

- **Why Snakemake?**  
  – Python-based “Make”-style workflow engine  
  – Declarative rules with input/output files  
  – Built-in support for cluster / cloud execution  

**Example `Snakefile`:**
```python
# Snakefile

# 1. Config
configfile: "config.yaml"

# 2. Samples
SAMPLES = config["samples"]

# 3. Rules
rule all:
    input:
        expand("counts/{sample}.counts.txt", sample=SAMPLES)

rule fastqc:
    input:
        r1="raw_data/{sample}_R1.fastq.gz",
        r2="raw_data/{sample}_R2.fastq.gz"
    output:
        "qc/fastqc/{sample}_R1_fastqc.html",
        "qc/fastqc/{sample}_R2_fastqc.html"
    shell:
        "fastqc -o qc/fastqc {input.r1} {input.r2}"

rule trim:
    input:
        r1="raw_data/{sample}_R1.fastq.gz",
        r2="raw_data/{sample}_R2.fastq.gz"
    output:
        r1="trimmed/{sample}_R1.trimmed.fastq.gz",
        r2="trimmed/{sample}_R2.trimmed.fastq.gz"
    shell:
        "cutadapt -q 20 -o {output.r1} -p {output.r2} {input.r1} {input.r2}"

# … additional rules for alignment, quantification, etc. …

**Example** config.yaml:
```yaml
samples:
  - SampleA
  - SampleB
  - SampleC
reference: "ref/genome.fa"
gtf:       "ref/annotations.gtf"
```
- #### Run the workflow: