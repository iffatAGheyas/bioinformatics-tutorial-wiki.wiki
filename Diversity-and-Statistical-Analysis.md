## 6.2.8 Diversity & Statistical Analysis

Once you have taxonomic profiles or ASV/OTU count tables, the next step is to quantify diversity within and between samples, and to identify taxa that differ between conditions.

---

### A. Alpha Diversity (Within‐Sample)

**Metrics**  
- **Shannon index**: accounts for both richness and evenness  
- **Simpson index**: emphasizes dominance (less sensitive to rare taxa)  

**QIIME 2**  
```bash
# Assuming you have an exported feature-table.biom and rooted phylogeny (for Faith’s PD):
qiime diversity alpha \
  --i-table feature-table.qza \
  --p-metric shannon \
  --o-alpha-diversity shannon_vector.qza

qiime diversity alpha \
  --i-table feature-table.qza \
  --p-metric simpson \
  --o-alpha-diversity simpson_vector.qza

# View results
qiime metadata tabulate \
  --m-input-file shannon_vector.qza \
  --o-visualization shannon_vector.qzv
```