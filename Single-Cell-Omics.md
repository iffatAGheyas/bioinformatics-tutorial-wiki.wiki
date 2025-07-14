## 6.1 Single-Cell Omics

Single-cell technologies let us profile gene expression (and other modalities) at cellular resolution. In this module we’ll cover a typical scRNA-seq workflow plus key analysis steps and tools.

### What We’ll Cover

#### [Data Types & Formats](https://github.com/iffatAGheyas/bioinformatics-tutorial-wiki/wiki/Data-Types-and-Formats)
- 10x Genomics Chromium (Cell Ranger matrices)  
- Smart-seq2 (full-length)  
- UMI vs. non-UMI protocols  

#### [Preprocessing & QC](https://github.com/iffatAGheyas/bioinformatics-tutorial-wiki/wiki/Preprocessing-and-QC)
- Demultiplexing & alignment (Cell Ranger, STARsolo)  
- Generating gene × cell count matrices  

#### [Quality Filtering](https://github.com/iffatAGheyas/bioinformatics-tutorial-wiki/wiki/Quality-Filtering)
- Remove low-quality cells (min genes, UMI counts)  
- Filter out genes expressed in few cells  
- Mitochondrial / ribosomal content checks  

#### [Normalization & Feature Selection](https://github.com/iffatAGheyas/bioinformatics-tutorial-wiki/wiki/Normalization-and-Feature-Selection)
- Library-size normalization (CPM, log1p)  
- SCTransform (Seurat) or scran’s deconvolution  
- Identify highly variable genes (HVGs)  

#### [Dimensionality Reduction & Clustering](https://github.com/iffatAGheyas/bioinformatics-tutorial-wiki/wiki/Dimension-Reduction-and-Clustering)
- PCA on HVGs  
- Neighborhood graph (k-NN)  
- UMAP / t-SNE visualization  
- Leiden / Louvain clustering  

#### [Marker Detection & Differential Expression](https://github.com/iffatAGheyas/bioinformatics-tutorial-wiki/wiki/Marker-Detection-and-Differential-Expression)
- Find markers per cluster  
- Wilcoxon, MAST tests  

#### [Trajectory & Pseudotime Analysis](https://github.com/iffatAGheyas/bioinformatics-tutorial-wiki/wiki/Trajectory-and-Pseudotime-Analysis)
- Monocle 3, Slingshot, scVelo (RNA velocity)  

#### [Multi-Omics & Batch Integration](https://github.com/iffatAGheyas/bioinformatics-tutorial-wiki/wiki/Multi%E2%80%90Omics-and-Batch-Integration)
- CITE-seq (protein + RNA)  
- Batch correction (Harmony, Seurat IntegrateData)  
- Multi-ome integration (MOFA2, Seurat WNN)  

#### [Visualization](https://github.com/iffatAGheyas/bioinformatics-tutorial-wiki/wiki/Visualization:-Single-Cell-Omics)
- Feature plots, dot plots, heatmaps  
- Trajectory / velocity streamlines  

#### [Simulation & Benchmarking (Optional)](https://github.com/iffatAGheyas/bioinformatics-tutorial-wiki/wiki/Simulation-and-Benchmarking-(Optional)-%E2%80%90-Splatter-(R)---%E2%80%90-dyngen-(Python))
- Splatter (R)  
- dyngen (Python)   (Optional)
- Splatter (R)  
- dyngen (Python)  
