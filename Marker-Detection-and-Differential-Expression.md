#### 6.1.6 Marker Detection & Differential Expression

Once cells are clustered, the next step is to identify **marker genes** that distinguish each cluster (putative cell type/state).  We’ll cover both **Wilcoxon rank‐sum** and **MAST**‐based tests in Seurat and Scanpy.

---

##### A. Seurat (R)

```r
library(Seurat)

# Assume `seurat_obj` already has clustering (seurat_obj$seurat_clusters)

# 1. Find markers for all clusters using Wilcoxon test
markers_wilcox <- FindAllMarkers(
  object     = seurat_obj,
  assay      = "RNA",
  slot       = "data",           # log‐normalized data
  only.pos   = TRUE,             # only positive markers
  min.pct    = 0.25,             # gene expressed in ≥25% of cells in either group
  logfc.threshold = 0.25,        # min log2 fold‐change
  test.use   = "wilcox"
)
# Inspect top markers for cluster 0
head(markers_wilcox[markers_wilcox$cluster==0, ], n=10)

# 2. (Optional) Use MAST for zero‐inflated models
markers_mast <- FindAllMarkers(
  object     = seurat_obj,
  assay      = "RNA",
  slot       = "data",
  only.pos   = TRUE,
  min.pct    = 0.25,
  logfc.threshold = 0.25,
  test.use   = "MAST"
)
head(markers_mast[markers_mast$cluster==0, ], n=10)

# 3. Key columns in output:
#   - gene: gene name
#   - cluster: cluster ID
#   - avg_log2FC: average log2 fold‐change between cluster vs. rest
#   - pct.1 / pct.2: fraction of cells expressing the gene in cluster / others
#   - p_val, p_val_adj: raw and adjusted p‐values

# 4. Visualize top markers
FeaturePlot(seurat_obj, features=c("GeneA","GeneB"), min.cutoff="q05", max.cutoff="q95")
VlnPlot(seurat_obj, features="GeneA", group.by="seurat_clusters", pt.size=0.1)
```
##### B. Scanpy (Python)
```python
import scanpy as sc

# Assume `adata` has `.obs['leiden']` clustering

# 1. Rank genes per cluster using Wilcoxon
sc.tl.rank_genes_groups(
    adata,
    groupby='leiden',
    method='wilcoxon',
    pts=True    # calculate pct.1 / pct.2
)

# 2. View results
sc.pl.rank_genes_groups(adata, n_genes=10, sharey=False)

# 3. Extract to DataFrame
import pandas as pd
wilcox_df = sc.get.rank_genes_groups_df(adata, group=None)
# Columns: 'names','scores','logfoldchanges','pvals','pvals_adj','pct_nz_group','pct_nz_rest'

# 4. (Optional) MAST via rpy2 / scanpy‐external
# Scanpy doesn’t natively support MAST; use Seurat or wrap MAST in R.

# 5. Plot individual markers
sc.pl.violin(adata, keys=["GeneA","GeneB"], groupby="leiden", jitter=0.4, multi_panel=True)

```
#### 6.1.6 Marker Detection Best Practices

- **min.pct** / **pts** filters ensure markers are not driven by extremely rare expression.  
- **logfc.threshold** avoids markers with negligible fold-changes.  
- Adjust **p_val_adj** for multiple testing (e.g., < 0.05).  
- **Validate** top markers by visual inspection (FeaturePlot / violin) before annotation.  
- When clusters are very small (< 30 cells), statistical power is limited—interpret with caution.  
