### 6.2.2 Data Types & Sequencing

Different metagenomic approaches generate distinct data modalities—understanding their characteristics is key to choosing the right analysis pipeline.

---

#### 16S rRNA Amplicon Sequencing

- **Target region**  
  - 16S rRNA gene contains hypervariable regions (V1–V9).  
  - Most common choices:  
    - **V4** (∼250 bp; primers 515F/806R)  
    - **V3–V4** (∼460 bp; primers 341F/806R)  

- **Library prep**  
  1. PCR amplify the chosen region with dual‐indexed primers  
  2. Clean up amplicons, pool libraries  
  3. Sequence on Illumina (2×150 bp or 2×250 bp)  

- **Output files** (`raw_data/`):  
  - `SampleA_S1_L001_R1_001.fastq.gz`  
  - `SampleA_S1_L001_R2_001.fastq.gz`  

- **Pros & Cons**  

  | Pros                                 | Cons                                   |
  |--------------------------------------|----------------------------------------|
  | Very cost‐effective per sample       | Only taxonomic, no functional data     |
  | Simple, mature pipelines (DADA2, QIIME2) | Limited resolution (genus/species)    |
  | Low sequencing depth required (10 K–50 K reads) | PCR biases, chimera formation |

---

#### Shotgun Metagenomics

- **Approach**  
  - Sequence **all DNA** in a sample—taxonomic profiling, gene/pathway quantification, and genome-resolved assembly.  

- **Short-read (Illumina)**  
  - **Library**: sheared genomic DNA → adapters → PCR → size selection (~350 bp inserts)  
  - **Sequencing**: 2×150 bp or 2×250 bp  
  - **Output**: paired FASTQ files, high accuracy, but limited in resolving repeats/complex regions  

- **Long-read (PacBio HiFi / Oxford Nanopore)**  
  - **Library**: minimal fragmentation, no PCR amplification (PCR-free when possible)  
  - **Sequencing**:  
    - PacBio HiFi: 10–25 kb reads at ≥ 99 % accuracy  
    - ONT: up to > 100 kb reads, variable accuracy (90–98 %)  
  - **Output**: single‐end FASTQ files, ideal for assembly and resolving structural variants  

- **Pros & Cons**  

  | Feature                 | Short-Read            | Long-Read                    |
  |-------------------------|-----------------------|------------------------------|
  | Read length             | 150–300 bp            | 10 kb–100 kb+               |
  | Per-base accuracy       | ≥ 99 %                | HiFi ≥ 99 %, ONT 90–98 %    |
  | Assembly quality        | Fragmented contigs    | Near‐complete MAGs           |
  | Cost per Gb             | Low                   | Moderate–high                |
  | Downstream tools        | Kraken2, MEGAHIT, HUMAnN3 | Flye, MetaFlye, Canu        |

- **Typical file layout**:  

Bioinformatics/
├─ raw_reads/
│ ├─ SampleA_R1.fastq.gz
│ ├─ SampleA_R2.fastq.gz # Illumina
│ ├─ SampleB.fastq.gz # Nanopore
└─ ref/
└─ databases/ # e.g. Kraken2 DB, SILVA/Greengenes


> **Key takeaway:**  
> - Use **16S amplicon** for large‐scale taxonomic surveys at low cost.  
> - Use **shotgun** (short and/or long reads) to recover functional potential, strain‐level diversity, and metagenome-assembled genomes (MAGs).  

