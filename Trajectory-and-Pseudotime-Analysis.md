#### 6.1.7 Trajectory & Pseudotime Analysis

Cells often exist along continuous processes (e.g. differentiation).  Trajectory inference orders cells in “pseudotime” and—as an extension—RNA velocity predicts future transcriptional states.  We cover three popular frameworks:

---

### A. Monocle 3 (R)

**Installation**  
```r
if (!requireNamespace("BiocManager", quietly=TRUE))
    install.packages("BiocManager")
BiocManager::install("monocle3")
```

**Basic Workflow**
```r
library(monocle3)
# 1) Convert Seurat or SCE to cell_data_set
cds <- as.cell_data_set(seurat_obj)  

# 2) Preprocess & reduce
cds <- preprocess_cds(cds, num_dim=50)
cds <- reduce_dimension(cds, reduction_method="UMAP")

# 3) Cluster & learn graph
cds <- cluster_cells(cds, reduction_method="UMAP")
cds <- learn_graph(cds)

# 4) Order cells in pseudotime
cds <- order_cells(cds, root_cells = choose_cells(cds, "start_cluster"))

# 5) Visualize trajectory
plot_cells(
  cds,
  color_cells_by = "pseudotime",
  label_groups_by_cluster=FALSE,
  show_trajectory_graph=TRUE
)
```
**Output:**
- A UMAP coloured by pseudotime (0 → max)  
- Trajectory graph connecting cell states  

#### B. Slingshot (R)

##### Installation
```r
BiocManager::install("slingshot")

```

**Basic Workflow**
```r
library(SingleCellExperiment)
library(slingshot)

# Assume `sce` is a SingleCellExperiment with PCA already computed
sce <- slingshot(
  sce,
  clusterLabels = 'seurat_clusters',
  reducedDim = 'PCA'
)

# Retrieve pseudotime for each lineage
pt <- slingPseudotime(sce)

# Plot in UMAP space
library(scater)
plotUMAP(sce, colour_by = pt[,1], size=1)  # lineage 1

```
#### 6.1.7 Trajectory & Pseudotime Analysis

##### B. Slingshot (R)

**Installation**  
```r
# install from Bioconductor
if (!requireNamespace("BiocManager", quietly = TRUE))
    install.packages("BiocManager")
BiocManager::install("slingshot")
```