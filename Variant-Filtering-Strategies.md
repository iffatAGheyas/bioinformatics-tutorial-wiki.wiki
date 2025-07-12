# Variant Filtering Strategies

- **Hard filters by QUAL, DP, MQ, etc.**  
  Apply simple threshold-based filters directly on your VCF using `bcftools` or `vcftools`. Common annotations and example thresholds:

| Tag  | Meaning                                   | Typical threshold |
|:-----|:------------------------------------------|:------------------|
| `QUAL` | Variant call quality score               | `> 30`            |
| `DP`   | Read depth at the site                   | `>= 10`           |
| `MQ`   | Root-mean-square mapping quality         | `> 40`            |
| `QD`   | Quality ÷ depth                           | `> 2.0`           |
| `FS`   | Strand bias (Phred-scaled)                | `< 60`            |


```bash
# Keep only variants with QUAL>30, depth>=10, mapping quality>40
bcftools filter \
  -i 'QUAL>30 & DP>=10 & MQ>40' \
  raw_snps_indels.vcf.gz \
  -Oz -o hardfiltered.vcf.gz

# Index for downstream tools
bcftools index hardfiltered.vcf.gz
```
- **Variant Quality Score Recalibration (VQSR) in GATK**  
  A machine-learning approach that models variant quality based on a “truth” set and then applies tranche-based filtering. Best used on large cohorts.

1. Build the recalibration model
