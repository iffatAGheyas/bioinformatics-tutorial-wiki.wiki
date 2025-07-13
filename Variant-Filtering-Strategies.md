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

<details>
<summary>Prerequisites</summary>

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