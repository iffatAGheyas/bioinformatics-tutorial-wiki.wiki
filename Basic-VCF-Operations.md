raw_snps_indels.vcf.gz 
## Basic VCF Operations (bcftools & vcftools)

- **View, filter & query**  
  - **bcftools**  
    ```bash
    # view all variants, or apply simple filters (e.g. QUAL>30, PASS only)
bcftools view raw_snps_indels.vcf.gz
```