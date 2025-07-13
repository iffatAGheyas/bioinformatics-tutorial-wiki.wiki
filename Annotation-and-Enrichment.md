# Annotation & Enrichment

Once you’ve filtered and hard-filtered your VCF, the next step is to **predict functional effects** and **annotate with external data** (allele frequencies, clinical significance).

## 1. Effect Prediction

### 1.1 SnpEff
```bash
# Install (via Conda is recommended)
conda install -c bioconda snpeff

# Download a pre‐built database (e.g. human GRCh38)
snpeff download GRCh38.86

# Annotate your VCF
snpeff -v GRCh38.86 \
  filtered.vcf.gz \
| bgzip -c > annotated.snpeff.vcf.gz

# Index for fast lookup
tabix -p vcf annotated.snpeff.vcf.gz
```
- **Output:** Adds an `ANN=` field to INFO.  
  **Example:**
  ```vcf
  #CHROM  POS     REF  ALT  …  INFO
  1       879317  G    A    …  ANN=A|missense_variant|MODERATE|TP53|…
```