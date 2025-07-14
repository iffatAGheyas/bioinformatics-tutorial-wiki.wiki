#### 6.1.2 Preprocessing & QC

After sequencing, the first step is to turn raw FASTQ files into a **gene × cell count matrix**, while performing basic QC to remove empty droplets or low-quality cells.

---

##### A. Demultiplexing & Alignment

1. **10x Genomics (Cell Ranger)**  
   - **Input**: raw BCL (Illumina) or FASTQ directory  
   - **Command**:
     ```bash
     cellranger count \
       --id=SampleA \
       --transcriptome=/path/to/refdata-cellranger \
       --fastqs=raw_data/SampleA/ \
       --sample=SampleA \
       --localcores=8 \
       --localmem=64
     ```
   - **What it does**:  
     - Demultiplexes BCL → per‐sample FASTQ (if needed)  
     - Aligns reads (STAR internally) to the reference  
     - Collapses UMIs, filters barcodes (empty‐droplet removal)  
     - Generates `outs/filtered_feature_bc_matrix/`  

2. **Open‐source: STARsolo**  
   - **Input**: paired trimmed FASTQ  
   - **Command**:
     ```bash
     mkdir -p align/STARsolo/SampleA
     STAR \
       --runThreadN 8 \
       --genomeDir ref/STAR_index \
       --readFilesIn trimmed/SampleA_R1.fastq.gz trimmed/SampleA_R2.fastq.gz \
       --readFilesCommand zcat \
       --soloType CB_UMI_Simple \
       --soloCBstart 1 --soloCBlen 16 \
       --soloUMIstart 17 --soloUMIlen 12 \
       --soloFeatures Gene \
       --soloOutFileNames align/STARsolo/SampleA/ Solo.out
     ```
   - **What it does**:  
     - Aligns reads in splice-aware mode  
     - Extracts cell barcodes (CB) & UMIs  
     - Produces `Solo.out/Gene/filtered` directory  

---

##### B. Generating Gene × Cell Matrices

Whether using Cell Ranger or STARsolo, the final filtered matrix is in **Matrix Market** format:

