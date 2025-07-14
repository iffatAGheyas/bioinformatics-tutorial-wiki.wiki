#### 6.1.1 Data Types & Formats

Single-cell RNA-seq comes in several flavors—each with its own library prep, data structure, and downstream handling requirements.

- **10x Genomics Chromium (Cell Ranger matrices)**  
  - **Platform**: droplet-based, microfluidic capture of thousands of cells  
  - **Library**: 3′ or 5′ end tagging, each transcript molecule is labeled with a cell barcode + UMI  
  - **Output files** (in `outs/filtered_feature_bc_matrix/`):  
    - `barcodes.tsv.gz` (list of cell barcodes)  
    - `features.tsv.gz` (list of features: genes or transcripts)  
    - `matrix.mtx.gz` (sparse gene × cell count matrix in Matrix Market format)  
  - **Processed by**: `cellranger count`, which also generates QC metrics, BAMs, and web summaries  

- **Smart-seq2 (full-length)**  
  - **Platform**: plate-based (96- or 384-well), manual or automated pipetting  
  - **Library**: full-length cDNA, typically no UMIs—each read is counted toward gene expression  
  - **Output files**:  
    - One or more FASTQ files per cell (R1/R2)  
    - After alignment (e.g. STAR or HISAT2): one BAM per cell  
    - Gene counts from `featureCounts`/`HTSeq‐count`: one count vector per cell or aggregated into a matrix  

- **UMI vs. non-UMI protocols**  
  - **UMI-based** (e.g. 10x, Drop-seq, Seq-Well)  
    - UMIs (Unique Molecular Identifiers) tag each original RNA molecule  
    - Enables removal of PCR duplicates → more accurate molecule counts  
  - **Non-UMI** (e.g. Smart-seq2, Quartz-seq)  
    - No molecular barcodes → read counts reflect PCR + sequencing biases  
    - Advantage: full-length transcript information (splice variants, SNPs)  

> **Why it matters**:  
> - Your downstream pipeline must know whether to collapse UMIs (to dedupe) or simply count reads.  
> - File formats differ: 10x gives you a sparse matrix, Smart-seq2 gives you per‐cell BAMs or fastq arrays.  
> - Full-length protocols allow isoform analysis; 3′/5′ tag‐based methods focus on gene‐level quantification.  
