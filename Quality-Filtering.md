#### 6.1.3 Quality Filtering

Before downstream analysis, it’s essential to remove low‐quality cells and uninformative genes.  Common QC filters include minimum gene/UMI counts per cell, excluding genes detected in very few cells, and removing cells with excessive mitochondrial or ribosomal reads.

---

##### A. Cell‐Level Filters

1. **Minimum genes detected**  
   – Remove cells with too few genes (e.g. < 200–500) to exclude empty droplets or damaged cells.  

2. **Minimum UMI (read) counts**  
   – Exclude cells with very low total counts (e.g. < 500–1 000), indicative of poor capture.  

3. **Mitochondrial content**  
   – Compute `% mito` = (counts from mitochondrial genes) / (total counts) × 100  
   – Typical cutoff: remove cells with `% mito` > 5–10% (sign of degraded cells).  

4. **Ribosomal content** (optional)  
   – Compute `% ribo` from RPS/RPL genes; very high values may indicate technical bias.

---

##### B. Gene‐Level Filters

1. **Minimum cells per gene**  
   – Remove genes expressed in very few cells (e.g. detected in < 3–5 cells) to reduce noise.  

---

##### C. Example Code

**Scanpy (Python)**  
```python
import scanpy as sc

# 1) Calculate basic QC metrics
sc.pp.calculate_qc_metrics(
    adata,
    qc_vars=['MT-'],            # automatically detect genes starting with 'MT-'
    percent_top=None,
    log1p=False,
    inplace=True
)

# 2) Filter cells
sc.pp.filter_cells(adata, min_genes=300)
sc.pp.filter_cells(adata, min_counts=1000)
adata = adata[adata.obs.pct_counts_mt < 10, :]

# 3) Filter genes
sc.pp.filter_genes(adata, min_cells=3)
```