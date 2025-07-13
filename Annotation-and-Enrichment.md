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
### 1.2 VEP (Ensembl Variant Effect Predictor)
```bash
# Install
conda install -c bioconda ensembl-vep

# Fetch cache for your species (once)
vep_install -a cf -s homo_sapiens -y GRCh38

# Annotate your VCF
vep \
  --cache --assembly GRCh38 \
  --vcf --compress_output bgzip \
  --input_file filtered.vcf.gz \
  --output_file annotated.vep.vcf.gz \
  --fields "Consequence,SYMBOL,IMPACT,Protein_position" \
  --fork 4

# Index
tabix -p vcf annotated.vep.vcf.gz
```
- **Output:** Adds a `CSQ=` field to INFO.  
  **Example:**
  ```vcf
  #CHROM  POS     REF  ALT  …  INFO
  1       879317  G    A    …  CSQ=A|missense_variant|MODERATE|TP53|…
```
## 2. Population-Frequency Annotation

### 2.1 Public Databases (gnomAD / 1000 Genomes)

```bash
# Download or point to a sites‐only VCF with AF info:
#   gnomad.genomes.r3.1.sites.vcf.gz

# Annotate
bcftools annotate \
  -a gnomad.genomes.r3.1.sites.vcf.gz \
  -c INFO/AF \
  annotated.snpeff.vcf.gz \
| bgzip -c > with_gnomad.vcf.gz

# Re‐index
tabix -p vcf with_gnomad.vcf.gz
```
- **Output:** INFO now contains `AF=<allele-frequency>`  
  **Example:** 
```bash
…;ANN=…;AF=0.0021;…

```
### 2.2 Custom Frequency Table

Prepare a simple TSV:

```tsv
#CHROM  POS    ID    AF
1        879317  .    0.0054
1        879450  .    0.0008

```