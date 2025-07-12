raw_snps_indels.vcf.gz 
## Basic VCF Operations (bcftools & vcftools)

- **View, filter & query**  
  - **bcftools**  
```bash
    # view all variants, or apply simple filters (e.g. QUAL>30, PASS only)
bcftools view raw_snps_indels.vcf.gz
bcftools view -i 'QUAL>30 && FILTER="PASS"' raw_snps_indels.vcf.gz 
```
  - **vcftools** 
```bash
 # extract SNPs only and write a new VCF
vcftools --gzvcf raw_snps_indels.vcf.gz --remove-indels --recode --stdout > snps_only.vcf
```
 **Sort & index**  

```bash
# sort VCF by CHROM/POS and compress
  bcftools sort -Oz -o sorted.vcf.gz raw_snps_indels.vcf.gz
 # build a tabix index for fast random access
  bcftools index sorted.vcf.gz
```
- **Summary statistics**
  - `bcftools stats`
```bash
# generate a full stats report
bcftools stats sorted.vcf.gz > stats.txt

# view a summary plot of those stats
plot-vcfstats -p vcf_plots/ stats.txt
```
- **vcftools**