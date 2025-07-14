## 4.9 Functional Enrichment

After you’ve identified a set of differentially expressed (DE) genes, functional enrichment helps you interpret them in terms of biological processes, pathways, and gene sets.  We’ll cover both **over-representation analysis (ORA)** and **gene set enrichment analysis (GSEA)** using R/Bioconductor.

---

### 1. Tools & Installation

```r
if (!requireNamespace("BiocManager", quietly=TRUE))
    install.packages("BiocManager")

# Core enrichment packages
BiocManager::install(c(
  "clusterProfiler",    # ORA & GSEA for GO/KEGG/Reactome
  "ReactomePA",         # Reactome pathway analysis
  "fgsea",              # fast preranked GSEA
  "org.Hs.eg.db"        # human gene annotations (replace for your organism)
))

# Optional visualization
BiocManager::install(c("enrichplot","ggplot2"))
```
## 2. Prepare Your Gene Lists
Assume you have a DESeq2 res object with log2FoldChange and padj, and you want genes with padj<0.05.
```r
library(clusterProfiler)
library(org.Hs.eg.db)

# 2.1 Extract significant genes
sig <- subset(res, padj < 0.05)
genes <- rownames(sig)

# 2.2 For GSEA: a preranked vector of all genes
ranked <- res$log2FoldChange
names(ranked) <- rownames(res)
ranked <- sort(ranked, decreasing=TRUE)
```
## 3. Over-Representation Analysis (ORA)
### 3.1 GO Biological Process
```r
ego_bp <- enrichGO(
  gene         = genes,
  OrgDb        = org.Hs.eg.db,
  keyType      = "ENSEMBL",
  ont          = "BP",
  pAdjustMethod= "BH",
  pvalueCutoff = 0.05,
  qvalueCutoff = 0.2
)
```
### 3.2 KEGG Pathways
```r
ekegg <- enrichKEGG(
  gene         = genes,
  organism     = "hsa",
  keyType      = "kegg",     # for human use "kegg"
  pvalueCutoff = 0.05
)
```
3.3 Reactome Pathways
```r
erct <- enrichPathway(
  gene         = genes,
  organism     = "human",
  pvalueCutoff = 0.05,
  pAdjustMethod= "BH"
)
```
## 4. Gene Set Enrichment Analysis (GSEA)
### 4.1 GO GSEA
```r
gsea_bp <- gseGO(
  geneList     = ranked,
  OrgDb        = org.Hs.eg.db,
  keyType      = "ENSEMBL",
  ont          = "BP",
  minGSSize    = 10,
  maxGSSize    = 500,
  pAdjustMethod= "BH",
  verbose      = FALSE
)
```
### 4.2 Fast GSEA with fgsea
```r
# Load hallmark gene sets from MSigDB (example)
pathways <- gmtPathways("h.all.v7.5.1.symbols.gmt")

fg <- fgsea(
  pathways    = pathways,
  stats       = ranked,
  minSize     = 15,
  maxSize     = 500,
  nperm       = 10000
)
```
## 5. Visualization
```r
library(enrichplot)
library(ggplot2)

# ORA barplot
barplot(ego_bp, showCategory=20) + ggtitle("GO:BP Over-representation")

# KEGG dotplot
dotplot(ekegg, showCategory=15) + ggtitle("KEGG Pathway ORA")

# GSEA enrichment plot
gseaplot2(gsea_bp, geneSetID = gsea_bp@result$ID[1])

# FGSEA volcano‐style plot
plotEnrichment(pathways[["HALLMARK_TNFA_SIGNALING_VIA_NFKB"]], ranked) +
  labs(title="TNFα signaling (GSEA)")

```
## 6. Export Results
```r
# Save tables to CSV
write.csv(as.data.frame(ego_bp@result),
          "results/GO_BP_ORA.csv", row.names=FALSE)
write.csv(as.data.frame(ekegg@result),
          "results/KEGG_ORA.csv", row.names=FALSE)
write.csv(as.data.frame(gsea_bp@result),
          "results/GO_BP_GSEA.csv", row.names=FALSE)
write.csv(fg, "results/fgsea_hallmark.csv", row.names=FALSE)
```
## 7. Tips & Best Practices

- **Multiple testing:** always adjust p-values (BH, q-value).  
- **Gene ID consistency:** ensure your DE gene IDs match the OrgDb `keyType` (ENSEMBL, SYMBOL, ENTREZ).  
- **Pathway databases:** version your GMT/OrgDb packages for reproducibility.  
- **Visual summaries:** dotplots and enrichment maps (via `emapplot`) help in clustering related terms.  
- **Interpretation:** focus on high-confidence, non-redundant terms and consider semantic-similarity clustering if GO lists are large.  
