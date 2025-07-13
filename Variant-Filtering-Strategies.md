# Variant Filtering Strategies

Once you have your raw VCF of variant calls, the next step is to filter for high-confidence sites. Below are three complementary approaches—from simple “hard” cuts on quality metrics, through machine-learning recalibration, to function-based filtering via annotation.

## 1. Hard-Filtering by Quality Metrics

Apply straightforward “if-then” criteria on site-level INFO fields such as `QUAL`, `DP` (depth), `MQ` (mapping quality), etc.

```bash
# 1.1 Filter out variants failing your thresholds
bcftools filter \
  -i 'QUAL>=30 && DP>=10 && MQ>=40' \
  raw_snps_indels.vcf.gz \
  -Oz -o hard_filtered.vcf.gz

# 1.2 Index the filtered VCF
bcftools index hard_filtered.vcf.gz

# 1.3 (Optional) Genotype-level filtering: keep only samples with GQ≥20 & DP≥10
bcftools view \
  -i 'FMT/GQ>=20 && FMT/DP>=10' \
  hard_filtered.vcf.gz \
  -Oz -o hard_filtered.genofilt.vcf.gz

bcftools index hard_filtered.genofilt.vcf.gz

```
- `QUAL` = Phred-scaled confidence in the variant call  
- `DP` = Total read depth at the site  
- `MQ` = Mean mapping quality of reads supporting the variant  

> ⚠️ Adjust thresholds based on your data (coverage, organism, sequencing technology).

## 2. Variant Quality Score Recalibration (VQSR) with GATK

A more sophisticated, machine-learning approach that builds a model from known “truth” sites (e.g. HapMap, Omni, 1000 Genomes).


1. **Install GATK 4** (via Conda is easiest):  
 
```bash
conda install -c bioconda gatk4

```
2.**Index your reference:**

```bash
# FASTA index for samtools
samtools faidx ref_genome.fa

# GATK Dictionary
gatk CreateSequenceDictionary \
  -R ref_genome.fa \
  -O ref_genome.dict
```
```bash
# 2.1 Build recalibration model
gatk VariantRecalibrator \
  -R ref_genome.fa \
  -V raw_snps_indels.vcf.gz \
  --resource:hapmap,known=false,training=true,truth=true,prior=15.0 hapmap.vcf \
  --resource:omni,  known=false,training=true,truth=false,prior=12.0 omni.vcf \
  --resource:1000G, known=false,training=true,truth=false,prior=10.0 1000G.vcf \
  -mode SNP \
  -O output.recal \
  --tranches-file output.tranches

# 2.2 Apply the recalibrated model
gatk ApplyVQSR \
  -R ref_genome.fa \
  -V raw_snps_indels.vcf.gz \
  --recal-file output.recal \
  --tranches-file output.tranches \
  --truth-sensitivity-filter-level 99.0 \
  -mode SNP \
  -O recalibrated_snps.vcf.gz

```
> The `--truth-sensitivity-filter-level` (e.g. 99.0) controls the balance between sensitivity and specificity.

## 3. Functional Filtering via Annotation

Use `snpEff` (or similar, e.g. VEP, ANNOVAR) to predict each variant’s impact on gene models, then filter by predicted effect (HIGH, MODERATE, etc.).

```bash
# 3.1 Install (conda recommended)
conda install -c bioconda snpeff

# 3.2 List available databases
snpEff databases | grep -i coli

# 3.3 Download the matching genome DB (e.g. E. coli K-12 MG1655)
snpEff download Escherichia_coli_str_k_12_substr_mg1655

```
If the download fails you can create your own “toy” DB:

```bash
# Create a local snpEff_data directory
mkdir -p snpEff_data/toy

# Write a minimal GFF3
cat > snpEff_data/toy/genes.gff3 <<‘EOF’
##gff-version 3
##sequence-region NC_000913.3 1 1000
NC_000913.3	.	gene	1	1000	.	+	.	ID=gene1;Name=DemoGene
EOF

# Edit snpEff.config (add at top):
# data.dir = /full/path/to/your/ Bioinformatics/snpEff_data
# toy.genome : Demo “toy” genome

# Build snpEff DB
snpEff build -gff3 -v toy

```

```bash
# 3.4 Annotate your VCF
snpEff ann -v Escherichia_coli_str_k_12_substr_mg1655 \
   recalibrated_snps.vcf.gz \
 > annotated_snps.vcf

# 3.5 Filter by predicted impact (HIGH only)
bcftools view \
  -i 'ANN[0].IMPACT="HIGH"' \
  annotated_snps.vcf \
  -Oz -o high_impact.vcf.gz

bcftools index high_impact.vcf.gz

```
**IMPACT categories:**
- `HIGH` = disruptive (e.g. stop gain)  
- `MODERATE` = non-disruptive but likely functional (e.g. missense)  
- `LOW` / `MODIFIER` = unlikely to change protein function  

## Additional Filters (optional)

```bash
vcftools --gzvcf annotated_snps.vcf.gz \
         --freq --out allele_freq
```
- **Strand-bias, read-position bias, clustered variants, etc.** via `bcftools filter` expressions on INFO fields (e.g. `INFO/SB`, `INFO/RPBZ`, `INFO/SOR`).

## Tips & Best Practices

1. **Choose thresholds** based on your specific experiment (coverage, error profile, organism).  
2. **Always index** (`.tbi`) after writing any new VCF.  
3. **Keep an audit trail:** embed your exact filtering commands into your pipeline’s log or Git history so you can reproduce every step.  
