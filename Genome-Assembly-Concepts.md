### 3.1 Genome Assembly Concepts

In this section we will cover:

- **Assembly Strategies** – reference-guided vs. de novo approaches  
- **Sequencing Technologies** – short reads (Illumina) vs. long reads (PacBio, Oxford Nanopore)  
- **k-mer & de Bruijn Graphs** – constructing and traversing the graph for assembly  
- **Overlap–Layout–Consensus (OLC)** – classic assembly via read overlap detection  
- **Assembly Metrics** – N50/L50, total length, completeness (e.g. BUSCO scores)  
- **Popular Tools** – SPAdes, Velvet (short reads); Canu, Flye (long reads)  
- **Hands-On Demo** – assemble a small bacterial genome and evaluate output  

### 3.1.1 Assembly Strategies

When reconstructing a genome from sequencing reads, there are two broad approaches:

#### A) Reference-Guided (a.k.a. “Mapping” or “Resequencing”)

You align your reads to a known reference genome and then call consensus.

**Workflow**

1. Index the reference
```bash
bwa index ref.fa

```
2. Map reads
```bash
bwa mem ref.fa reads_R1.fastq reads_R2.fastq \
  | samtools sort -o aln.bam
samtools index aln.bam

```
3. Call variants & consensus
```bash
samtools mpileup -uf ref.fa aln.bam \
  | bcftools call -c - \
  | bcftools consensus -o consensus.fa

```
#### Pros
- Very fast & low-memory  
- Highly accurate in conserved regions  
- Straightforward variant calling downstream  

#### Cons
- Cannot discover large structural variants easily  
- Biased by the reference (reference “gaps” remain unassembled)  
- Fails when there’s no close reference  

#### Typical Use Cases
- Human resequencing (whole-genome, exome)  
- Pathogen outbreak tracking against a known strain  

---

### B) De Novo (assembly “from scratch”)

You assemble reads into contigs without any reference.

**Workflow** (de Bruijn graph example with SPAdes)

1. Run SPAdes
```bash
spades.py \
  -1 reads_R1.fastq -2 reads_R2.fastq \
  -o spades_out/
```
2. Inspect contigs
```bash
less spades_out/contigs.fasta

```
3. Evaluate assembly
```bash
quast spades_out/contigs.fasta -o quast_report/

```
### Pros
- Unbiased; can recover novel sequences  
- Captures large insertions / structural variants  
- No requirement for a “close” reference  

### Cons
- Higher compute (CPU / RAM)  
- Assemblies can be fragmented (especially with short reads)  
- Requires careful k-mer choice & parameter tuning  

### Typical Use Cases
- Novel microbial genome assembly  
- Metagenome assembly  
- Polyploid or highly divergent species  

| Feature                 | Reference-Guided              | De Novo                          |
|-------------------------|-------------------------------|----------------------------------|
| **Input requirement**   | High-quality reference        | Only reads                       |
| **Compute cost**        | Low                           | Moderate → High                  |
| **Bias**                | Reference bias                | Reference-free                   |
| **Complexity detection**| Limited                       | Good (SVs, novel sequences)      |
| **Downstream processing** | Variant calling, consensus  | Contig scaffolding, annotation   |

✅ **Section 3.1.1 complete**: “Assembly Strategies – reference-guided vs de novo”
