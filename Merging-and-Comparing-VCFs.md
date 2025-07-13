# Merging & Comparing VCFs

Once you have annotated and filtered VCFs for multiple samples or multiple callers, you often need to:

1. **Merge** them into a joint VCF  
2. **Compute set intersections** (shared vs. unique sites)  
3. **Quantify concordance** (how often two call sets agree)

Below are common workflows using `bcftools`.

## 1. Multi-Sample Merging (`bcftools merge`)

Merge two or more VCFs (same reference) into a single “multi-sample” VCF:
```bash
# Example: merge three per‐sample VCFs into one joint VCF
bcftools merge \
  --threads 4 \
  -O z \
  -o merged.vcf.gz \
  sample1.filtered.vcf.gz \
  sample2.filtered.vcf.gz \
  sample3.filtered.vcf.gz

# Create an index for fast queries
tabix -p vcf merged.vcf.gz

```
- `-O z` → compressed VCF (bgzip)  
- `--threads` → parallel processing  
- **Output:** one VCF with three genotype columns (`GT`)
```vcf
#CHROM  POS   ID  REF ALT  QUAL  FILTER  INFO  FORMAT  sample1  sample2  sample3
1       12345 .   G   A    50    PASS    .     GT:DP   0/1:12   0/0:15   1/1:18

```
> ⚠️ All inputs must use the same reference FASTA, contig names, and have synchronized chromosomes.

## 2. Intersection & Differences (`bcftools isec`)

Split two or more VCFs into sets of **shared** and **unique** sites:
```bash
# Compare two call‐sets: A.vcf.gz and B.vcf.gz
bcftools isec \
  -p isec_out \
  -n=2 A.vcf.gz B.vcf.gz
```
- `-p isec_out` → output directory  
- `-n=2` → “only sites present in both”  
- It will create files:

```yaml
isec_out/
├── 0000.vcf    # sites unique to A
├── 0001.vcf    # sites unique to B
└── 0002.vcf    # sites common to A & B

```
To get all intersections and unique-sets simultaneously, omit `-n`:

```bash
bcftools isec -p isec_all A.vcf.gz B.vcf.gz
# produces:
#   0000.vcf : A only
#   0001.vcf : B only
#   0002.vcf : A ∩ B
#   0003.vcf : union(A,B) – not commonly used
```
## 3. Concordance Metrics

### 3.1 `bcftools stats` + `plot-vcfstats`

Generate summary statistics on pairwise concordance:

```bash
# Stats on comparison of two VCFs
bcftools stats \
  A.vcf.gz B.vcf.gz \
> concord_stats.txt

# Plot them
plot-vcfstats -p concord_plots concord_stats.txt
```
This yields:

- **Venn diagrams** of shared vs unique  
- **Ti/Tv ratios**, heterozygosity, depth distributions  
- **ROC-like curves** of genotype concordance

### 3.2 `bcftools gtcheck`

Check sample-to-sample genotype discordance:
```bash
# Compare genotypes between samples in one multi‐sample VCF
bcftools gtcheck \
  -g merged.vcf.gz \
  --threads 2 \
  --output err_summary.txt
```
- Reports per-pair mismatch rates  
- Good for detecting sample swaps or contamination

#### 3.3 `vcftools --diff-discordance`

If you have `vcftools` installed:
```bash
vcftools \
  --vcf A.vcf \
  --diff B.vcf \
  --diff‐method 2 \
  --out vcftools_diff

```
- Produces `.diff.sites_in_A`, `.diff.sites_in_B`, and `.discordance` files

| Task                 | Command                           | Output                                      |
|----------------------|-----------------------------------|---------------------------------------------|
| **Merge**            | `bcftools merge …`                | `merged.vcf.gz` with all samples’ GTs       |
| **Intersect/Unique** | `bcftools isec -p dir A B`        | `dir/0000.vcf`, `0001.vcf`, `0002.vcf`      |
| **Concordance Stats**| `bcftools stats A B`              | `concord_stats.txt` + `concord_plots/`      |
| **Genotype Check**   | `bcftools gtcheck -g merged`      | `err_summary.txt`                           |
| **VCF-Compare**      | `vcftools --diff …`               | `*.discordance`, `*.sites_in_*`             |

**Tips:**
- Always re-index VCFs after any filtering or merging (`tabix -p vcf`).
- For >2 VCF comparisons, use `bcftools isec -n +2` to find sites in _at least_ two of N call-sets.
- Visualising intersection Venns in R/Python (e.g. UpSet plots) can give a clearer overview when N > 3.

This completes the Merging & Comparing VCFs section of your pipeline.

