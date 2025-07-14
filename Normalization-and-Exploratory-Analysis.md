### 4.7 Normalization & Exploratory Analysis

Once you have your raw count matrix, you need to normalize to account for sequencing depth and compositional biases, then explore sample relationships to detect outliers or batch effects.

---

#### 4.7.1 TPM and CPM Calculation

- **CPM** (Counts Per Million) normalizes for library size:
<img width="882" height="212" alt="image" src="https://github.com/user-attachments/assets/c634853c-88a9-45a4-8737-f35501885401" />

- **TPM** (Transcripts Per Million) also accounts for gene length:
  1. Compute Reads Per Kilobase (RPK):  
<img width="638" height="174" alt="image" src="https://github.com/user-attachments/assets/8483a441-81ed-4f7d-967b-1d35da0bf079" />

 2. Scale so that RPKs sum to 1 million per sample:  
<img width="688" height="204" alt="image" src="https://github.com/user-attachments/assets/ce26a8bd-4465-4c68-93c7-d889834fffcf" />

**R example (CPM via edgeR, TPM via tximport)**  
```r
# install.packages("edgeR"); BiocManager::install("tximport")
library(edgeR)
library(tximport)

# assume 'counts' is a gene-by-sample matrix and 'txi' from tximport
# 1) CPM
dge <- DGEList(counts=counts)
cpm_mat <- cpm(dge)

# 2) TPM (if txi has abundance in TPM)
tpm_mat <- txi$abundance

# Quick checks
head(cpm_mat[,1:3])
head(tpm_mat [,1:3])
```
#### 4.7.2 PCA
Principal Component Analysis reveals major sources of variation (batch, treatment, outliers).

```r
# install.packages("pheatmap"); BiocManager::install("DESeq2")
library(DESeq2)
library(pheatmap)

# Using DESeq2’s variance‐stabilizing transform
dds <- DESeqDataSetFromMatrix(countData=counts,
                              colData=coldata,   # your samplesheet
                              design=~ Condition + Batch)
vsd <- vst(dds, blind=FALSE)

# PCA
pcaData <- plotPCA(vsd, intgroup=c("Condition","Batch"), returnData=TRUE)
percentVar <- round(100 * attr(pcaData, "percentVar"))

ggplot(pcaData, aes(PC1, PC2, color=Condition, shape=Batch)) +
  geom_point(size=3) +
  xlab(paste0("PC1: ",percentVar[1],"% variance")) +
  ylab(paste0("PC2: ",percentVar[2],"% variance")) +
  theme_minimal()
```
#### 4.7.3 Hierarchical Clustering
Cluster samples by overall expression similarity.

```r
# Distance matrix on VST data
mat <- assay(vsd)
dist_samples <- dist(t(mat))
hc <- hclust(dist_samples, method="ward.D2")

# Plot dendrogram
plot(hc, main="Sample Clustering", sub="", xlab="", cex=0.8)

```
Or as a heatmap of top variable genes:
```r
# select top 500 variable genes
var_genes <- head(order(rowVars(mat), decreasing=TRUE), 500)
mat_sub   <- mat[var_genes, ]
pheatmap(mat_sub,
         scale="row",
         annotation_col=coldata[,c("Condition","Batch")])

```


#### Next Steps

- If you see clear batch effects, include `Batch` in your differential‐expression model.  
- Identify and potentially remove outlier samples before testing.  
- Proceed to differential expression once normalization and QC look satisfactory.  

